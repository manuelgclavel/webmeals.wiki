## Contracts
* pk : contract's identifier (internal)
* name : contract's name (public)
* residence: identifier of the contract's residence

### invariants
* [Contract-Unique-Name] contracts have different names
* [Contract-Residences] contracts' residences are not null and exists

### notes
- contracts are not associated to periods. instead, contracts
are associated to users, and users are associated to periods.

### check
- contracts should not be changed if they have an <i>active</i> user
linked to it.