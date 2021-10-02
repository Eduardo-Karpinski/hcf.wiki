```
public static void main(String[] args) {
	Map<String, Object> fieldAndNewValue = Map.of("text", "WOW");
	long total = new HCFConnection<>(MyEntity.class).massiveUpdate(fieldAndNewValue,
			"id", 1, HCFParameter.GREATERTHANOREQUALTO, HCFOperator.NONE);
	System.out.println("Number of entities updated: " + total);
}
```