```
public static void main(String[] args) {
	HCFOrder order1 = new HCFOrder(true, "country", 200, 0);
	HCFOrder order2 = new HCFOrder(true, "orderDate", null, null);
		
	List<Sale> result = new HCFConnection<>(Sale.class).search(Arrays.asList(order1, order2));
	result.forEach(System.out::println);
}
```