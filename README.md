# University Campus Supermarket 🛒

A prototype web interface for a campus supermarket and delivery service integrated with the Islamic University of Madinah portal.  
The system aims to make it easy for students and faculty living on campus to order groceries and daily necessities online and receive them in their dorms.

## Project overview

Many students and teachers live on campus but have limited access to affordable groceries and household items.  
Local campus stores offer few products, high prices, and no fresh items, while external supermarkets are far, require transportation, and waste study time.  
This project proposes an online supermarket, accessible from the existing university website, that allows users to browse items, place orders, and get low‑cost delivery inside campus. [file:77]

## Main features

- Browse products by clear visual categories (snacks, fruits and vegetables, bakery, dairy and eggs, plastic items, household supplies, personal care, beverages). [file:77]  
- View popular products section to quickly access frequently ordered items. [file:77]  
- Student account page with personal information, previous orders, delivery address, and password management. [file:77]  
- Shopping cart and checkout page showing order summary, delivery fee, and dorm location details before placing the order. [file:77]  
- Designed as a prototype UI to validate requirements and gather feedback before full system implementation. [file:77]

## System design (high level)

The full system is designed using a layered architecture with: [file:77]  
- **User Interface layer** for the web portal and potential mobile app.  
- **Authentication & Business Logic layer** to handle university login, order validation, and rules (fees, limits, campus‑only delivery).  
- **Core Business Logic layer** for inventory, payments, delivery management, and notifications.  
- **System Support & Data Storage layer** for databases, security, and integration with university systems.  

UML class and use case diagrams describe entities such as `Student`, `SupermarketService`, `Cart`, `Order`, `DeliveryAgent`, `Supermarket`, and `Inventory`, and how they interact during browsing, ordering, and delivery. [file:77]

## Documentation

For full problem statement, survey results, UML diagrams, and detailed architecture description, see the project report:

- [Download the full PDF documentation](./SE-project-1-UPDATED.pdf) [file:77]
