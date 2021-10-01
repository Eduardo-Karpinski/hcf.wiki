```
public static void main(String[] args) {
        // if the parameter is true then count will do a distinct search
	long count = new HCFConnection<>(MyEntity.class).count(false);
	System.out.println(count);
}
```