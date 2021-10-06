```
public static void main(String[] args) {
	List<Object> distinct1 = new HCFConnection<>(Sale.class).getDistinctField("orderPriority");
	distinct1.forEach(System.out::println);



	List<Object> distinct2 = new HCFConnection<>(Sale.class).getDistinctField("orderPriority",
			"orderPriority", "C", HCFParameter.NOTEQUAL, HCFOperator.NONE);
	
	distinct2.forEach(System.out::println);
}
```