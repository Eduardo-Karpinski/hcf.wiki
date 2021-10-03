# org.hibernate.LazyInitializationException
Some options for this the problem are:
* @OneToMany(..., fetch = FetchType.EAGER)
* @LazyCollection(LazyCollectionOption.FALSE)
* hibernate.enable_lazy_load_no_trans=true
* @HCFRelationship