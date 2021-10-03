```
public static void main(String[] args) {
	List<Sale> result = new HCFConnection<>(Sale.class).search(Arrays.asList(
			new HCFOrder(true, "country", 200, 0), 
			new HCFOrder(true, "orderDate", null, null)));
	result.forEach(System.out::println);
}
```