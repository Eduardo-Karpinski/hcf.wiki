```
public static void main(String[] args) {
	List<MyEntity> entities = new HCFConnection<>(MyEntity.class).all();
	entities.forEach(System.out::println);
}
```