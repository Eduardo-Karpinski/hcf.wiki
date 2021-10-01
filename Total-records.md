```
public static void main(String[] args) {
	long count = new HCFConnection<>(MyEntity.class).count(false);
	System.out.println(count);
}
```