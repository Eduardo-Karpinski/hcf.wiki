```
public static void main(String[] args) {
		
	// only for one field
	List<Object[]> result1 = new HCFConnection<>(Sale.class).bringAddition(null, Arrays.asList("totalCost"));
		
	System.out.println(result1.get(0));
		
	// for two or more fields 
	List<Object[]> result2 = new HCFConnection<>(Sale.class).bringAddition(null, Arrays.asList("totalCost", "totalProfit"));
		
	for (Object[] value : result2) {
		System.out.println(value[0]);
		System.out.println(value[1]);
	}
		
	// for one or more fields with grouping
	List<Object[]> result = new HCFConnection<>(Sale.class).bringAddition(
			Arrays.asList(new HCFOrder(true, "country", null, 0)),
			Arrays.asList("unitsSold", "totalProfit"), 
			"country", null, HCFParameter.GROUPBY, HCFOperator.NONE);
		
	for (Object[] value : result) {
		System.out.println(value[0] + " - " + value[1] + " - " + value[2]);
	}
		
}
```