# 🧾 Tenancy Agreement Generator

A modern web-based application built with the TALL stack (TailwindCSS, Alpine.js, Laravel, Livewire) that simplifies and automates the creation of legally valid tenancy and property-related agreements.

## 🚀 Features

### Core Features (MVP)
- **Smart Form System** - Step-by-step input form with validation and auto-save
- **Real-time Document Editing** - WYSIWYG editor with live preview
- **Professional PDF Export** - High-quality PDF generation (behind paywall)
- **LHDN Stamping Service** - Direct integration with Malaysia's Inland Revenue Board
- **Multi-User Support** - Role-based access for Property Owners, Agents, and Admins
- **Secure Payment System** - Integrated with FPX/Stripe/DuitNow

### Pricing Options
- **Download Only** (RM 9.90) - PDF generation and download
- **Download + Stamping** (RM 29.90) - PDF + automatic LHDN stamping submission

## 🛠️ Tech Stack

- **Frontend**: TailwindCSS, Alpine.js, Livewire
- **Backend**: Laravel 12, PHP 8.2+
- **Database**: MySQL/PostgreSQL
- **Authentication**: Laravel Fortify
- **PDF Generation**: DomPDF/Snappy
- **Payment**: Laravel Cashier
- **Testing**: Pest PHP

## 📋 Requirements

- PHP 8.2 or higher
- Composer
- Node.js & NPM
- MySQL or PostgreSQL database

## 🚀 Quick Start

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd agreement
   ```

2. **Install dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Environment setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Configure your database**
   Edit `.env` file with your database credentials:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=agreement_db
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

5. **Run migrations**
   ```bash
   php artisan migrate
   ```

6. **Build assets**
   ```bash
   npm run build
   ```

7. **Start the development server**
   ```bash
   php artisan serve
   ```

### Quick Setup Script
Alternatively, use the automated setup:
```bash
composer run setup
```

## 🏗️ Project Structure

```
├── app/
│   ├── Http/Controllers/     # HTTP Controllers
│   ├── Livewire/            # Livewire Components
│   ├── Models/              # Eloquent Models
│   └── Providers/           # Service Providers
├── database/
│   ├── migrations/          # Database Migrations
│   ├── factories/           # Model Factories
│   └── seeders/            # Database Seeders
├── resources/
│   ├── views/              # Blade Templates
│   ├── css/                # Stylesheets
│   └── js/                 # JavaScript
├── routes/                 # Route Definitions
├── tests/                  # Test Files
└── documents/              # Project Documentation
```

## 👥 User Roles

- **Property Owner** - Individual managing rental properties
- **Real Estate Agent** - Handles multiple tenants/properties
- **Tenant** - Views or signs documents
- **Admin** - Manages templates, users, and transactions

## 🔄 Workflow

1. User registers and logs in
2. Selects agreement type (Tenancy/SPA)
3. Fills out step-by-step form
4. Reviews and edits generated agreement
5. Chooses payment option (Download Only or Download + Stamping)
6. Completes payment
7. Downloads PDF and/or receives stamped document

## 🧪 Testing

Run the test suite:
```bash
php artisan test
```

Or using Pest directly:
```bash
./vendor/bin/pest
```

## 📈 Development Roadmap

### Phase 1 (Current) - MVP
- ✅ User authentication and roles
- ✅ Form input system
- ✅ Template engine
- ✅ Document editor
- 🔄 PDF generation with paywall
- 🔄 Payment system integration

### Phase 2 - LHDN Integration
- 📋 LHDN e-Stamping API integration
- 📋 Admin dashboard for transaction management
- 📋 Stamping submission tracking

### Phase 3 - AI Enhancement
- 📋 Vector database integration
- 📋 Amazon Bedrock AI assistance
- 📋 Intelligent clause suggestions

### Phase 4 - Advanced Features
- 📋 Digital signature integration
- 📋 Multi-language support
- 📋 Subscription model

## 🔧 Configuration

### Payment Gateway Setup
Configure your payment providers in `.env`:
```env
STRIPE_KEY=your_stripe_key
STRIPE_SECRET=your_stripe_secret
```

### LHDN Integration (Phase 2)
```env
LHDN_API_URL=https://mytax.hasil.gov.my/api
LHDN_API_KEY=your_api_key
```

## 📊 Success Metrics

- Agreement generation success rate: >95%
- PDF generation success rate: >95%
- Payment conversion rate: ≥20%
- Average generation time: <2 minutes
- LHDN stamping success rate: >90%

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support and questions:
- Create an issue in this repository
- Contact: [Your Contact Information]

## 📚 Documentation

- [Product Requirements Document](documents/PRD.md)
- [Laravel Documentation](https://laravel.com/docs)
- [Livewire Documentation](https://livewire.laravel.com)
- [TailwindCSS Documentation](https://tailwindcss.com)

---

**Built with ❤️ using the TALL Stack**