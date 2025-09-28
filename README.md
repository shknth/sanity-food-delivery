# Sanity Food Delivery CMS

A comprehensive Content Management System built with Sanity for food delivery applications. This CMS provides structured content schemas for restaurants, dishes, categories, and featured items.

## 🍕 Features

- **Restaurant Management** - Complete restaurant profiles with details, coordinates, and ratings
- **Menu Management** - Structured dish schemas with pricing, descriptions, and images
- **Category System** - Organized food categories for easy browsing
- **Featured Content** - Highlight special dishes and promotions
- **Rich Text Support** - Block content for detailed descriptions
- **Image Management** - Integrated media handling for food photos
- **Real-time Preview** - Live content updates with Sanity Vision

## 🛠️ Tech Stack

- **Sanity 3.0** - Headless CMS with structured content
- **React 18.2** - Modern React components for the studio
- **TypeScript** - Type-safe development
- **Styled Components** - CSS-in-JS styling
- **ESLint & Prettier** - Code quality and formatting

## 📋 Content Schemas

### Restaurant
- Name, description, and contact information
- Geographical coordinates for delivery mapping
- Rating system and review integration
- Category classification and featured status
- Opening hours and delivery information

### Dish
- Name, description, and detailed information
- Pricing and portion details
- High-quality food photography
- Category association
- Allergen and dietary information

### Category
- Food category definitions
- Custom icons and branding
- Hierarchical organization
- Display preferences

### Featured Content
- Promotional dishes and restaurants
- Seasonal campaigns
- Special offers and discounts
- Banner content management

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Sanity account

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/shknth/sanity-food-delivery.git
   cd sanity-food-delivery
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Sanity project**
   ```bash
   npx sanity init
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Access Sanity Studio**
   - Open [http://localhost:3333](http://localhost:3333)
   - Log in with your Sanity account
   - Start managing your food delivery content

## 📝 Available Scripts

- **`npm run dev`** - Start development server
- **`npm run start`** - Start production server
- **`npm run build`** - Build for production
- **`npm run deploy`** - Deploy to Sanity
- **`npm run deploy-graphql`** - Deploy GraphQL API

## 🗂️ Project Structure

```
sanity-food-delivery/
├── schemas/
│   ├── blockContent.js    # Rich text content schema
│   ├── category.js        # Food category schema
│   ├── dish.js           # Individual dish schema
│   ├── featured.js       # Featured content schema
│   ├── restaurant.js     # Restaurant schema
│   └── index.js          # Schema exports
├── static/               # Static assets
├── .sanity/             # Sanity configuration
├── sanity.config.ts     # Main Sanity configuration
├── sanity.cli.ts        # CLI configuration
└── package.json         # Dependencies and scripts
```

## 🔧 Configuration

### Environment Setup
1. Create a new Sanity project at [sanity.io](https://sanity.io)
2. Update `sanity.config.ts` with your project details
3. Configure your dataset and API version
4. Set up authentication and permissions

### Schema Customization
- Modify schemas in the `schemas/` directory
- Add new content types as needed
- Update field validations and required fields
- Customize the studio interface

## 🌐 Integration

This CMS is designed to work with:
- **React Native** food delivery apps
- **Next.js** web applications
- **Flutter** mobile applications
- **Any frontend** via Sanity's APIs

### API Access
- **REST API** - Direct HTTP requests
- **GraphQL** - Structured queries
- **GROQ** - Sanity's query language
- **Real-time** - WebSocket connections

## 🚀 Deployment

### Sanity Studio
```bash
npm run build
npm run deploy
```

### GraphQL API
```bash
npm run deploy-graphql
```

## 📱 Frontend Integration

Example query for fetching restaurants:
```javascript
const query = '*[_type == "restaurant"]{
  name,
  description,
  image,
  rating,
  category->{name},
  dishes[]->{name, price, image}
}';
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the UNLICENSED license.

## 🔗 Resources

- [Sanity Documentation](https://www.sanity.io/docs)
- [GROQ Query Language](https://www.sanity.io/docs/groq)
- [Schema Types](https://www.sanity.io/docs/schema-types)
- [Sanity Studio](https://www.sanity.io/docs/sanity-studio)

---

**Built with ❤️ for the food delivery community**