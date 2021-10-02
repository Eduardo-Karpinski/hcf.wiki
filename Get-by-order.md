```
public static void main(String[] args) {
	List<MyEntity> entities = new HCFConnection<>(MyEntity.class).search(Arrays.asList(new HCFOrder(false, "text", null, 0)));
	entities.forEach(System.out::println);
}
```