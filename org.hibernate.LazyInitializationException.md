# org.hibernate.LazyInitializationException
Some options for this the problem are:
* @OneToMany(..., fetch = FetchType.EAGER)
* @LazyCollection(LazyCollectionOption.FALSE)
* hibernate.enable_lazy_load_no_trans=true (this reduces efficiency and can only be a viable solution for a limited number of use cases)

**but with HCF just annotate its parent class with @HCFRelationship**

```
@Entity
@HCFRelationship
public class MyEntityWithRelation {
```