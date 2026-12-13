# Full-stack Developer Capstone: Cars Dealership

**Project name:** Cars Dealership (IBM Full-Stack Developer Capstone, xrwvm-fullstack_developer_capstone)

A responsive web application for Cars Dealership, a national car retailer in the U.S. Users can see the list of dealership branches, filter them by state, view a dealer's details and reviews, and (after logging in) post their own reviews. Each review is analyzed by a sentiment analyzer microservice.

## Technologies

- Django (user management, car makes/models, proxy services) with SQLite
- React front end (Login, Register, Dealers, Dealer, Post Review)
- Node.js / Express API with MongoDB (dealers and reviews)
- Flask + NLTK sentiment analyzer deployed on IBM Cloud Code Engine
- Docker, Kubernetes, GitHub Actions (CI/CD linting)
