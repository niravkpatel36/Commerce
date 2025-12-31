# Commerce

A full-stack e-commerce auction platform inspired by online marketplaces like Amazon/eBay. The application enables users to create auction listings, place competitive bids, track items through watchlists, and interact through comments, all backed by a robust Django architecture.

The project emphasizes clean data modeling, server-side validation, and well-structured application design using Django’s ORM, authentication system, and admin tools.

## Features

### User Authentication and Access Control

- Secure user registration, login, and logout
- Permission-based actions for bidding, commenting, and auction management
- Listing creators can close their own auctions

### Auction Listings

- Create listings with title, description, starting bid, image URL, and category
- Active listings page displaying all open auctions
- Individual listing pages showing full details and current price

### Bidding System

- Enforces minimum starting bids
- Prevents bids lower than the current highest bid
- Automatically tracks the highest bidder
- Determines and displays the winning bidder when an auction is closed

### Watchlist

- Users can add and remove listings from a personal watchlist
- Dedicated watchlist page for tracking saved auctions

### Comments

- Authenticated users can post comments on listings
- Comments are displayed in chronological order on each listing page

### Categories

- Listings organized by category
- Category pages display all active auctions within the selected category

### Admin Dashboard

- Administrative interface for managing users, listings, bids, and comments
- Full create, read, update, and delete capabilities via Django Admin

### Architecture Overview

- **Models** define users, listings, bids, comments, and categories with clear relationships and constraints
- **Views** handle request validation, permissions, and business logic
- **Templates** render dynamic server-side content
- **Forms** manage user input and enforce validation rules
- **Admin interface** supports moderation and data management

## Setup and Installation

### Clone the repository
```
git clone https://github.com/niravkpatel36/Commerce.git
cd commerce
```

### Create and activate a virtual environment
```
python -m venv venv
```

- **Windows**
```
venv\Scripts\activate
```
- **macOS/Linux**
```
source venv/bin/activate
```

### Install dependencies
```
pip install -r requirements.txt
```

### Apply database migrations
```
python manage.py makemigrations
python manage.py migrate
```

### Create a superuser for admin access
```
python manage.py createsuperuser
```

### Run the development server
```
python manage.py runserver
```

The web application will be served at http://127.0.0.1:8000/

## Future Improvements

- Enhanced UI
- Deployment to a cloud platform
