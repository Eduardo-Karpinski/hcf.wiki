```
public static void main(String[] args) {
		
	// creating a record
	MyEntity entity1 = new MyEntity();
	entity1.setText("HCF is best");
	new HCFConnection<>(MyEntity.class).save(entity1);
		
	// updating the registry
	MyEntity entity2 = new MyEntity();
	entity2.setId(1L); // update entity when primary key is populated 
	entity2.setText("HCF is best");
	new HCFConnection<>(MyEntity.class).save(entity2);
		
}
```