```
public static void main(String[] args) {
	List<String> result = new HCFConnection<>(Sale.class).getDistinctField("orderPriority");
	result.forEach(System.out::println);
}
```