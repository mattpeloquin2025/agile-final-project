# Need the ability to delete a product from the catalog

**As a** catalog administrator  
**I need** the ability to delete a product from the catalog  
**So that** discontinued or invalid products can be removed

### Details and Assumptions
* A product is deleted using its unique identifier.
* The system returns a not-found response when the product does not exist.

### Acceptance Criteria

```gherkin
Given a product exists in the catalog
When a request is made to delete the product
Then the product is removed and can no longer be retrieved
```

### Setup Reference

- Requirement: 4
- Label: `enhancement`
- Estimate: 3
- Initial board column: `Product Backlog`
- Assign to Sprint milestone: Yes
- Required end-of-sprint column: `Sprint Backlog`
