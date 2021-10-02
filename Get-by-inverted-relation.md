```
public static void main(String[] args) {
	// the parameters are: child entity, relation field name, child id
	List<MyEntity> childs = new HCFConnection<>(MyEntity.class).getByInvertedRelation(MyEntityChild.class, "childs", 2);
	childs.forEach(System.out::println);
}
```