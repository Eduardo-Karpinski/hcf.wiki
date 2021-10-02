```
public static void main(String[] args) {
	// massiveDelete also accepts List<HCFSearch> 
	long total = new HCFConnection<>(MyEntity.class).massiveDelete("id", 20, HCFParameter.GREATERTHANOREQUALTO, HCFOperator.NONE);
	System.out.println("Number of entities deleted: " + total);
}
```