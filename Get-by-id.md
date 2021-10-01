```
public static void main(String[] args) {
	MyEntity entity = new HCFConnection<>(MyEntity.class).getById(150);
	System.out.println(entity);
}
```