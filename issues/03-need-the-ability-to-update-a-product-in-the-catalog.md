# Need the ability to update a product in the catalog

**As a** catalog administrator  
**I need** the ability to update a product in the catalog  
**So that** product information remains accurate and current

### Details and Assumptions
* An existing product can be updated using its unique identifier.
* Only valid fields supplied in the request are changed.

### Acceptance Criteria

```gherkin
Given a product exists and valid changes are provided
When a request is made to update the product
Then the changes are saved and the updated product is returned
```

### Setup Reference

- Requirement: 3
- Label: `enhancement`
- Estimate: 5
- Initial board column: `Product Backlog`
- Assign to Sprint milestone: Yes
- Required end-of-sprint column: `In Progress`
