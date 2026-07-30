# Agile Final Project

This public repository supports the final project for the IBM DevOps & Software Engineering Professional Certificate.

The project uses GitHub Issues and a public Kanban board named **Final Project** to plan and simulate a two-week sprint for the back-end product catalog of an e-commerce website.

## Stakeholder Requirements

1. Need the ability to create a product in the catalog.
2. Need the ability to retrieve a product from the catalog.
3. Need the ability to update a product in the catalog.
4. Need the ability to delete a product from the catalog.
5. Need the ability to Like a product in the catalog.
6. Need the ability to Dislike a product in the catalog.
7. Need the ability to list all products in the catalog.
8. Need the ability to query a subset of products in the catalog.
9. Must be hosted in the cloud.
10. Must have automation to deploy new changes to the cloud.

## Required Naming Conventions

- Repository: `agile-final-project`
- GitHub Project: `Final Project`
- Issue template: `.github/ISSUE_TEMPLATE/user-story.md`
- Milestone: `Sprint`
- Labels: `enhancement` and `technical debt`
- Board columns:
  - `Icebox`
  - `Product Backlog`
  - `Sprint Backlog`
  - `In Progress`
  - `Review/QA`
  - `Done`

## Required Backlog Setup

- Requirements 7 and 8 belong in **Icebox**.
- Requirements 1–6 and 9–10 begin in **Product Backlog**.
- Product Backlog order follows the stakeholder requirement order.
- Requirements 9 and 10 are labeled **technical debt**.
- All other requirements are labeled **enhancement**.
- The top five Product Backlog stories include Gherkin acceptance criteria.
- The top four Product Backlog stories are assigned to the two-week **Sprint** milestone and moved to **Sprint Backlog**.

## Required End-of-Sprint State

- **Done:** Requirements 1 and 2
- **In Progress:** Requirement 3
- **Sprint Backlog:** Requirement 4
- **Icebox:** Requirements 7 and 8
