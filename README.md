# Football Jersey Store

A React-based e-commerce frontend for browsing and purchasing football jerseys from top clubs and national teams. Features product catalog, shopping cart, and checkout flow with local state management.

## Features

- 🏆 **Browse Football Jerseys** - Explore jerseys from major clubs (Barcelona, Liverpool, etc.) and national teams (Argentina, Brazil, France, etc.)
- 🛒 **Shopping Cart** - Add jerseys to cart, update quantities, and remove items
- 💳 **Checkout Process** - Multi-step checkout with customer details collection
- 📦 **Product Details** - Detailed information including material, care instructions, and team history
- 🎨 **Responsive Design** - Clean and intuitive UI with CSS styling

## Tech Stack

- **Frontend:** React 18, React Router
- **Styling:** CSS, Styled Components
- **Icons:** FontAwesome, React Icons
- **State Management:** React Hooks (useState)

## Project Structure

```
frontend/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── Navbar.js
│   │   ├── Footer.js
│   │   ├── HeroSection.js
│   │   ├── FeaturedJerseys.js
│   │   └── PromotionalSection.js
│   ├── pages/               # Page components
│   │   ├── CartPage.js
│   │   ├── CheckoutPage.js
│   │   ├── ConfirmationPage.js
│   │   ├── ProceedCheckoutPage.js
│   │   └── JerseysPage.js
│   ├── data/
│   │   └── jerseys.js       # Jersey database with detailed product info
│   ├── App.js               # Main app with routing
│   └── index.js
├── public/
└── package.json

backend/                     # Basic Flask backend (incomplete)
├── app.py
├── models.py
├── auth.py
├── routes.py
├── orders.py
└── requirements.txt
```

## Installation & Setup

### Frontend

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The application will open at `http://localhost:3000`

### Backend (Optional)

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. Run the Flask server:
```bash
python app.py
```

## Available Routes

- `/` - Home page with featured jerseys
- `/jerseys` - Browse all available jerseys
- `/jersey/:id` - Jersey detail page
- `/cart` - Shopping cart
- `/checkout` - Checkout process
- `/confirmation` - Order confirmation

## Product Database

The application includes jerseys from:

**Club Teams:**
- Barcelona (Home, Away, Third kits)
- Liverpool
- And more...

**National Teams:**
- Argentina
- Brazil
- France
- Germany
- Spain
- England
- Netherlands
- Portugal
- Belgium
- Uruguay
- Mexico
- USA

Each jersey includes:
- Product images
- Pricing
- Material composition
- Quality description
- Team history and information
- Washing and care guidelines

## Available Scripts

In the frontend directory, you can run:

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Runs tests
- `npm eject` - Ejects from create-react-app (irreversible)

## Features in Development

- 🔗 Backend API integration for real data persistence
- 💰 Payment gateway integration
- 👤 User authentication and account management
- 📧 Order notifications
- ⭐ Product reviews and ratings

## Contributing

Contributions are welcome! Please feel free to submit pull requests with improvements.

## License

This project is open source and available for educational purposes.

## Authors

Created by **Harsh(me)** and amy friend **Atharva** ([atharva10cam](https://github.com/atharva10cam))


