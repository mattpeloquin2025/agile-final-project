# Need the ability to retrieve a product from the catalog

**As a** customer  
**I need** the ability to retrieve a product from the catalog  
**So that** I can view product details before deciding whether to purchase it

### Details and Assumptions
* A product is retrieved by its unique identifier.
* The system returns a not-found response when the identifier does not exist.

### Acceptance Criteria

```gherkin
Given a product exists in the catalog
When the product is requested by its unique identifier
Then the product details are returned
```

### Setup Reference

- Requirement: 2
- Label: `enhancement`
- Estimate: 2
- Initial board column: `Product Backlog`
- Assign to Sprint milestone: Yes
- Required end-of-sprint column: `Done`
