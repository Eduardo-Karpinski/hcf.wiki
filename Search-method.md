```
public static void main(String[] args) {
		
	// searchWithOneResult should be used when you are sure the return is 1 and only 1
	MyEntity entity = new HCFConnection<>(MyEntity.class).searchWithOneResult(null, 
				"text", "Hi, Welcome to the HCF Wiki", HCFParameter.EQUAL, HCFOperator.NONE); 
	System.out.println(entity);
		
	// search methods support infinite parameters
	List<MyEntity> entities = new HCFConnection<>(MyEntity.class).search(null, 
			"id", 1, HCFParameter.EQUAL, HCFOperator.NONE,
			"id", 2, HCFParameter.EQUAL, HCFOperator.OR);
		
	entities.forEach(System.out::println);
		
	HCFSearch search1 = new HCFSearch("id", 1, HCFParameter.EQUAL, HCFOperator.NONE);
	HCFSearch search2 = new HCFSearch()
			.setField("id")
			.setValue(2)
			.setParameter(HCFParameter.EQUAL)
			.setOperator(HCFOperator.OR);
		
	// List<HCFSearch> searchs = new ArrayList<HCFSearch>();
	// searchs.add(search1);
	// searchs.add(search2);
		
	List<MyEntity> entitiesWithHCFSearch = new HCFConnection<>(MyEntity.class).search(null, Arrays.asList(search1, search2));
	entitiesWithHCFSearch.forEach(System.out::println);
		
}
```