# Phone Number Directory

A Laravel-based single page application that categorizes and validates country phone numbers using enterprise-level **Service & Repository** architecture with OOP principles and clean code practices.

## Overview

This application provides a comprehensive phone number directory with validation for five African countries:
- **Cameroon** (+237)
- **Ethiopia** (+251) 
- **Morocco** (+212)
- **Mozambique** (+258)
- **Uganda** (+256)

Built with modern enterprise architecture patterns including dependency injection, repository pattern, and service layer separation.

## Features

### Core Functionality
- ✅ **Phone Number Validation**: Custom regex validation for each country
- ✅ **Country Detection**: Automatic country identification from phone number format
- ✅ **Server-side Filtering**: Filter by country and validation state
- ✅ **Server-side Pagination**: Efficient pagination with 15 items per page
- ✅ **Search Functionality**: Search across phone numbers, countries, and codes
- ✅ **Real-time Statistics**: Dashboard with validation statistics

### Technical Features
- ✅ **Service & Repository Architecture**: Enterprise-level separation of concerns
- ✅ **Dependency Injection**: Proper IoC container usage with service providers
- ✅ **Interface Segregation**: Repository contracts for flexible data access
- ✅ **Business Logic Layer**: Centralized service layer for complex operations
- ✅ **Code Standards**: Following Laravel conventions and SOLID principles
- ✅ **No External Libraries**: Custom validation without libphonenumber
- ✅ **Responsive Design**: Modern UI with Tailwind CSS
- ✅ **SQLite Database**: Lightweight database solution

## Quick Start

1. **Setup the Application**:
```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate:fresh

# Seed with sample data
php artisan db:seed --class=PhoneNumberSeeder

# Start development server
php artisan serve
```

2. **Access the Application**:
   - Open `http://localhost:8000` in your browser
   - Browse phone numbers with filtering and pagination
   - View real-time statistics on the dashboard

## Architecture

### Service & Repository Components

#### 1. **Repository Layer** (Data Access)
- **Interface**: `app/Contracts/PhoneNumberRepositoryInterface.php`
- **Implementation**: `app/Repositories/PhoneNumberRepository.php`
- **Purpose**: Abstract data access operations
- **Features**:
  - Database queries and filtering
  - Pagination and sorting
  - Statistics generation
  - Bulk operations support

#### 2. **Service Layer** (Business Logic)
- **Service**: `app/Services/PhoneNumberService.php`
- **Purpose**: Centralized business logic and validation
- **Features**:
  - Data processing and validation
  - Complex business operations
  - Input sanitization
  - Error handling and logging

#### 3. **Validation Service** (Utility)
- **Service**: `app/Services/CountryPhoneValidator.php`
- **Purpose**: Phone number validation logic
- **Features**: 
  - Country-specific regex patterns
  - Phone number parsing and validation
  - Country detection from number format
  - Clean, testable methods

#### 4. **Model Layer** (Data Representation)
- **Model**: `app/Models/PhoneNumber.php`
- **Purpose**: Data entity representation (simplified)
- **Features**:
  - Data attributes and casting
  - Query scopes for filtering
  - Accessor methods for formatted display
  - Focused on data concerns only

#### 5. **Controller Layer** (HTTP Interface)
- **Controller**: `app/Http/Controllers/PhoneNumberController.php`
- **Purpose**: Handle HTTP requests and delegate to services
- **Features**:
  - Thin controllers with minimal logic
  - Service layer delegation
  - JSON API endpoints
  - Clean HTTP request/response handling

#### 6. **Dependency Injection**
- **Provider**: `app/Providers/PhoneNumberServiceProvider.php`
- **Purpose**: Service container bindings
- **Features**:
  - Interface to implementation bindings
  - Singleton service registration
  - Dependency injection setup

### Validation Rules

Each country has specific validation patterns:

```php
'Cameroon' => [
    'code' => '+237',
    'regex' => '/^\(237\)\ ?[2368]\d{7,8}$/'
],
'Ethiopia' => [
    'code' => '+251', 
    'regex' => '/^\(251\)\ ?[1-59]\d{8}$/'
],
// ... etc
```

## Database Schema

The `phone_numbers` table structure:
- `id` - Primary key
- `phone_number` - Original phone number string
- `country` - Detected country name
- `country_code` - Country code (+237, +251, etc.)
- `number` - Number part without country code
- `is_valid` - Boolean validation status
- `timestamps` - Created/updated timestamps

## API Endpoints

### Web Routes
- `GET /` - Main application interface (server-side rendered)

### API Routes (JSON)
- `GET /api/phone-numbers` - Phone numbers data with filtering and pagination
- `GET /api/phone-numbers/statistics` - Statistics data
- `GET /api/phone-numbers/filters` - Available filter options
- `POST /api/phone-numbers/validate` - Bulk validation of existing numbers
- `POST /api/phone-numbers/validate-single` - Validate single number without saving
- `POST /api/phone-numbers/import` - Import phone numbers with duplicate detection

## Usage Examples

### Filtering
- **By Country**: Select a country from the dropdown
- **By State**: Choose "Valid" or "Invalid" 
- **By Search**: Type to search phone numbers or countries
- **Combined**: Use multiple filters simultaneously

### Pagination
- Navigate through pages using pagination controls
- Filters are preserved across page changes
- Shows current page info (e.g., "Showing 1 to 15 of 32 results")

## Code Quality

### Enterprise Architecture Patterns
- **Repository Pattern**: Abstract data access with interfaces
- **Service Layer Pattern**: Centralized business logic
- **Dependency Injection**: IoC container with service providers
- **Interface Segregation**: Clean contracts and implementations

### SOLID Principles Applied
- **Single Responsibility**: Each class has one clear purpose
- **Open/Closed**: Easy to extend without modification
- **Liskov Substitution**: Repository implementations are interchangeable
- **Interface Segregation**: Focused, cohesive interfaces
- **Dependency Inversion**: Depend on abstractions, not concretions

### Clean Code Practices
- **Meaningful Names**: Clear, descriptive method and variable names
- **Small Methods**: Functions focused on single tasks
- **No Magic Numbers**: Constants defined for patterns and limits
- **Documentation**: Comprehensive PHPDoc comments
- **Error Handling**: Graceful handling with detailed reporting
- **Input Sanitization**: Validated and cleaned data throughout

## Testing

Sample data includes both valid and invalid numbers for testing:

**Valid Examples**:
- `(237) 22234567` - Cameroon
- `(251) 111234567` - Ethiopia  
- `(212) 512345678` - Morocco

**Invalid Examples**:
- `(237) 12345678` - Wrong starting digit
- `(999) 123456789` - Unknown country code
- `+44 20 7946 0958` - Unsupported format

## Development

The application follows enterprise Laravel architecture:
- **Service & Repository Pattern** with dependency injection
- **Contract-based development** with interfaces
- **Layered architecture** for separation of concerns
- **Eloquent ORM** for database operations  
- **Blade templating** engine for views
- **Artisan commands** for CLI operations
- **PSR-4 autoloading** and **PSR standards** compliance
- **Service Provider** pattern for dependency registration

### Architecture Flow
```
HTTP Request → Controller → Service → Repository → Model → Database
                    ↓         ↓         ↓
              Validation  Business   Data Access
                         Logic      Operations
```

### Testing Strategy
- **Unit Tests**: Mock repository interfaces for service testing
- **Integration Tests**: Test complete request flow  
- **Repository Tests**: Use in-memory database for data layer
- **Service Tests**: Mock dependencies for business logic testing

## Browser Support

- Modern browsers with ES6+ support
- Responsive design for mobile and desktop
- Progressive enhancement with JavaScript
- Graceful fallback for non-JS users

## Architecture Benefits

### Maintainability
- **Clear Separation**: Each layer has distinct responsibilities
- **Single Source of Truth**: Business logic centralized in services
- **Easy Debugging**: Clear flow from controller to database
- **Consistent Patterns**: Standardized approach across the application

### Testability
- **Mock-friendly**: Interfaces enable easy mocking for unit tests
- **Isolated Testing**: Each layer can be tested independently
- **Business Logic Tests**: Service layer contains testable business rules
- **Data Layer Tests**: Repository pattern enables database testing

### Scalability
- **Horizontal Scaling**: Service layer can be extracted to microservices
- **Performance**: Repository pattern enables query optimization
- **Caching**: Easy to add caching layers at repository level
- **Load Balancing**: Stateless design supports distributed deployment

### Extensibility
- **New Features**: Easy to add without breaking existing code
- **Different Data Sources**: Repository interface supports multiple implementations
- **API Versions**: Service layer can support multiple API versions
- **Third-party Integration**: Clean interfaces for external service integration

## Files Overview

### Core Architecture Files
- `app/Contracts/PhoneNumberRepositoryInterface.php` - Repository contract
- `app/Repositories/PhoneNumberRepository.php` - Data access implementation
- `app/Services/PhoneNumberService.php` - Business logic layer
- `app/Services/CountryPhoneValidator.php` - Validation utility
- `app/Providers/PhoneNumberServiceProvider.php` - Dependency injection setup
- `app/Http/Controllers/PhoneNumberController.php` - HTTP interface
- `app/Models/PhoneNumber.php` - Data entity (simplified)

### Supporting Files
- `database/migrations/` - Database schema
- `database/seeders/` - Sample data generation
- `resources/views/` - User interface templates
- `routes/web.php` - Application routes
- `ARCHITECTURE.md` - Detailed architecture documentation