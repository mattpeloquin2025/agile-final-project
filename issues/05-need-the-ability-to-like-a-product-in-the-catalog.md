# Need the ability to Like a product in the catalog

**As a** customer  
**I need** the ability to Like a product in the catalog  
**So that** I can express positive feedback about a product

### Details and Assumptions
* Each product stores a running count of likes.
* A valid Like request increases the count by one.

### Acceptance Criteria

```gherkin
Given a product exists in the catalog
When a customer likes the product
Then the product's like count increases by one
```

### Setup Reference

- Requirement: 5
- Label: `enhancement`
- Estimate: 2
- Initial board column: `Product Backlog`
- Assign to Sprint milestone: No
- Required end-of-sprint column: `Product Backlog`
