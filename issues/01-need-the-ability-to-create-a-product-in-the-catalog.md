# Need the ability to create a product in the catalog

**As a** catalog administrator  
**I need** the ability to create a product in the catalog  
**So that** new products can be added and made available to customers

### Details and Assumptions
* A product includes a name, description, price, category, and availability status.
* The system assigns a unique identifier to each new product.

### Acceptance Criteria

```gherkin
Given valid product information is provided
When a request is made to create the product
Then the product is saved in the catalog and its unique identifier is returned
```

### Setup Reference

- Requirement: 1
- Label: `enhancement`
- Estimate: 3
- Initial board column: `Product Backlog`
- Assign to Sprint milestone: Yes
- Required end-of-sprint column: `Done`
