```
public static void main(String[] args) {
	// for 1 value
	Object total1 = new HCFConnection<>(MyEntity.class).bringAddition(Arrays.asList("value1"));
	System.out.println("total: " + total1);
		
	// for 2 values 
	Object[] total2 = (Object[]) new HCFConnection<>(MyEntity.class).bringAddition(Arrays.asList("value1", "value2"));
	System.out.println("total value1: " + total2[0]);
	System.out.println("total value2: " + total2[1]);
}
```