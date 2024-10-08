### Online Book Store Application - Planning & Documentation

---

### Overview

This project is an online bookstore application designed to allow users to browse, search for books, manage their shopping cart and wishlist, and proceed with checkout. The application includes user authentication features and integrates popular services for user login.

---

### Key Features
![OnlineBookStoreMindMap](https://github.com/user-attachments/assets/50ab5f6e-821e-45b6-9b6b-da3ba20ca1be)

1. **Authentication:**
    - Users will have the ability to:
        - **Login** to the application using email and password, or via OAuth 2.0 (Google).
        - **Register** as a new user to create an account.
    - **Authentication Options:**
        - Firebase Authentication or Google OAuth 2.0 for secure user sign-in.
    
2. **Book Search:**
    - Users can search the catalog for books by name, author, or category.

3. **Cart Management:**
    - **Add to Cart:** Users can add books to their cart.
    - **Remove from Cart:** Users can remove items from their cart.
    - **View Cart:** Users can view all items in their cart, along with total price and any applicable discounts.
    - **Checkout:** Users can proceed to checkout, with future payment integrations.

4. **Wishlist Management:**
    - **Add to Wishlist:** Users can save books to a wishlist.
    - **Remove from Wishlist:** Users can remove books from their wishlist.

---

### Technologies

- **Frontend:**
    - **React.js** for a responsive and dynamic user interface.
    - **TypeScript/JavaScript** for strong type-checking and maintainability in the frontend logic.
  
- **Backend:**
    - **Spring Boot** for building the REST API, handling business logic, and managing data transactions.
  
- **Databases:**
    - **MongoDB** for managing non-relational data, especially for the user cart and wishlist.
    - **MySQL** is used to manage structured data, particularly for storing user and book information.

---

### Entity Definitions
![erddiragram](https://github.com/user-attachments/assets/ff01ad1e-0f0e-4a7a-ba23-c605cd37e740)

#### 1. **User Entity**
   ```typescript
   User {
      id: string,          // Unique identifier for the user
      name: string,        // Full name of the user
      email: string,       // Email address for login and communication
      cart: Cart[],        // Array of cart items the user has
      wishlist: Wishlist[] // Array of wishlist items for the user
   }
   ```

#### 2. **Book Entity**
   ```typescript
   Book {
      id: string,          // Unique book identifier
      name: string,        // Name of the book
      author: string,      // Author of the book
      price: number,       // Price of the book
      description: string, // Short description or summary of the book
      image: string,       // URL or path to the book's cover image
      category: string     // Category or genre of the book (e.g., fiction, non-fiction)
   }
   ```

#### 3. **Cart Entity**
   ```typescript
   Cart {
      id: string,            // Unique identifier for the cart
      totalPrice: number,     // Total price of all items in the cart
      discount: number,       // Any applied discount (e.g., promotional codes)
      totalItems: number,     // Number of total items in the cart
      itemList: CartItem[]    // Array of cart items
   }

   CartItem {
      id: string,            // Unique identifier for the cart item
      quantity: number,       // Quantity of the book in the cart
      book: Book              // Reference to the book object
   }
   ```

#### 4. **Wishlist Entity**
   ```typescript
   Wishlist {
      id: string,         // Unique identifier for the wishlist entry
      book: Book          // Reference to the book object
   }
   ```

---

### API Endpoints

#### **Authentication**
- `POST /auth/login`: User login with email/password or OAuth 2.0.
- `POST /auth/register`: Register a new user.

#### **Books**
- `GET /books`: Fetch all books.
- `GET /books/search`: Search for books by name, author, or category.

#### **Cart**
- `POST /cart`: Add a book to the cart.
- `DELETE /cart/{itemId}`: Remove an item from the cart.
- `GET /cart`: Get the user's cart details.
- `POST /cart/checkout`: Proceed to checkout.

#### **Wishlist**
- `POST /wishlist`: Add a book to the wishlist.
- `DELETE /wishlist/{bookId}`: Remove a book from the wishlist.
- `GET /wishlist`: Get all items in the wishlist.

---

### Architecture

The application will follow a **3-tier architecture**:

1. **Presentation Layer (Frontend):**
    - React.js + TypeScript to build the user interface.
    - Responsive design to ensure cross-device compatibility.

2. **Business Logic Layer (Backend):**
    - Spring Boot will serve as the core business logic and API layer, providing endpoints for handling user requests (e.g., authentication, cart management, book search).

3. **Data Layer:**
    - MongoDB and MySQL will be used for different data persistence needs:
        - **MongoDB** for handling more dynamic, nested, or flexible data structures (e.g., carts, wishlists).
        - **MySQL** for structured, relational data (e.g., user information, book details).

---

### Future Enhancements

- **Book Adding:** Allow admin users to add new books to the database.
- **Payment Gateway Integration:** Integration with services like Stripe or PayPal for handling payments during checkout.
- **Reviews and Ratings:** Allow users to rate and review books.
- **Advanced Search Filters:** Add more filters like price range, rating, and publication date to enhance book search functionality.

---

This document outlines the high-level architecture, technology stack, and key entities for the Online Book Store application. Each feature and API will be built iteratively to allow for scalable growth and future enhancements.