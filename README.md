# Computerized Tourist Information System

A comprehensive, professional web-based tourist information management system built with PHP, MySQL, and Tailwind CSS. This system provides complete functionality for managing tourist destinations, accommodations, events, and bookings with both user and admin interfaces.

## 🌟 Features

### **Frontend (Tourist Portal)**
- **User Registration & Authentication** - Secure login system with password hashing
- **Browse Destinations** - Comprehensive listings of tourist sites, hotels, and events
- **Advanced Search & Filtering** - Search by name, location, category, type, and price
- **Booking System** - Complete reservation system with automatic confirmation codes
- **User Dashboard** - View booking history, manage reservations, and personal profile
- **Responsive Design** - Mobile-first design that works on all devices
- **Interactive Maps Ready** - Built-in support for Google Maps integration

### **Admin Panel**
- **Comprehensive Dashboard** - Statistics, recent activity, and analytics
- **Content Management** - Full CRUD operations for tourist sites, hotels, and events
- **User Management** - Manage registered users and their permissions
- **Booking Management** - View and manage all bookings with status updates
- **Review System** - Approve and manage user reviews and ratings
- **Multi-Admin Support** - Different admin roles (super_admin, admin, moderator)
- **Activity Logging** - Track all system activities and admin actions

### **Core Functionality**
- **Tourist Sites Management** - Historical, natural, cultural, adventure, and religious sites
- **Hotel Management** - Budget, mid-range, luxury hotels and resorts
- **Event Management** - Festivals, concerts, exhibitions, and sports events
- **Booking System** - Automatic confirmation codes and email notifications
- **Review & Rating System** - User-generated content with moderation
- **Favorites System** - Users can save favorite destinations
- **Search Engine** - Advanced search with multiple filters and sorting options

## 🏗️ Technology Stack

### **Backend**
- **PHP 7.4+** - Server-side scripting
- **MySQL 5.7+** - Relational database
- **PDO** - Secure database connections
- **Password Hashing** - bcrypt for secure password storage
- **Session Management** - Secure user sessions

### **Frontend**
- **HTML5 & CSS3** - Modern web standards
- **Tailwind CSS** - Utility-first CSS framework
- **JavaScript (ES6+)** - Interactive functionality
- **Font Awesome 6** - Professional icons
- **Google Fonts (Inter)** - Modern typography

### **Security Features**
- **Input Validation** - Server-side validation and sanitization
- **SQL Injection Prevention** - Prepared statements throughout
- **XSS Protection** - Output encoding and sanitization
- **CSRF Protection** - Token-based form protection
- **File Upload Security** - Type validation and size limits
- **Role-Based Access Control** - Different permission levels

### **Key Relationships**
- Users can make multiple bookings
- Items can have multiple reviews
- Users can save multiple favorites
- Categories organize all content types
- Bookings link users to specific items

## 🚀 Installation

### **1. Database Setup**
```sql
-- Create database
CREATE DATABASE tourist_info_system;

-- Import schema
mysql -u username -p tourist_info_system < database_setup.sql
```

### **2. Configuration**
Update `config/config.php` with your database credentials:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'your_username');
define('DB_PASS', 'your_password');
define('DB_NAME', 'tourist_info_system');
```

### **3. Web Server Setup**
- Place files in web server document root
- Ensure proper permissions (755 for directories, 644 for files)
- Configure URL rewriting if needed

### **4. Default Access**

**Admin Panel:**
- URL: `http://yourdomain.com/admin/`
- Username: `admin`
- Password: `admin123`

**User Registration:**
- Register new accounts through the frontend
- Email verification ready for implementation

## 📋 Usage Guide

### **For Tourists (Frontend)**

1. **Registration/Login**
   - Create account or login
   - Browse destinations by category
   - Use search and filters to find specific items

2. **Booking Process**
   - Select item and click "Book Now"
   - Choose dates and number of people
   - Review booking details
   - Receive confirmation code

3. **Manage Bookings**
   - View booking history in "My Bookings"
   - Cancel bookings if needed
   - Leave reviews for completed visits

### **For Administrators**

1. **Dashboard**
   - View system statistics and analytics
   - Monitor recent activity and bookings
   - Access quick management tools

2. **Content Management**
   - Add/edit tourist sites, hotels, and events
   - Upload images and set pricing
   - Manage categories and classifications

3. **User Management**
   - View all registered users
   - Manage user permissions and status
   - Monitor user activity and bookings

4. **Review Moderation**
   - Approve or reject user reviews
   - Manage rating system
   - Handle user feedback

## 🔧 Customization

### **Adding New Features**

1. **Payment Integration**
   - Add payment gateway (Stripe, PayPal)
   - Implement in `controllers/BookingController.php`
   - Update booking status after payment

2. **Email Notifications**
   - Configure SMTP settings
   - Use PHPMailer or similar library
   - Add email templates for different events

3. **Maps Integration**
   - Add Google Maps API key
   - Implement map display for locations
   - Add directions and distance calculations

4. **Multi-language Support**
   - Add language files
   - Implement language switching
   - Translate all interface text

### **Design Customization**

1. **Color Scheme**
   - Update Tailwind CSS classes
   - Modify brand colors in CSS
   - Consistent theming across all pages

2. **Layout Changes**
   - Modify header/footer includes
   - Update grid systems
   - Responsive design adjustments

3. **New Content Types**
   - Add new database tables
   - Create corresponding models and controllers
   - Update admin interface

## 🔒 Security Best Practices

### **Implemented**
- Password hashing with bcrypt
- SQL injection prevention with PDO
- XSS protection with output encoding
- File upload validation and restrictions
- Session management and timeout
- Role-based access control

### **Recommended Enhancements**
- Two-factor authentication
- Rate limiting for login attempts
- Content Security Policy (CSP)
- Regular security audits
- SSL/TLS encryption
- Database backups

## 📈 Performance Optimization

### **Database**
- Proper indexing on all tables
- Optimized queries with joins
- Pagination for large datasets
- Caching for frequently accessed data

### **Frontend**
- Minified CSS and JavaScript
- Image optimization and compression
- Lazy loading for images
- CDN for static assets

### **Caching**
- Browser caching headers
- Database query caching
- Session storage optimization
- Template caching

## 🐛 Troubleshooting

### **Common Issues**

1. **Database Connection Error**
   - Check database credentials
   - Verify MySQL service is running
   - Ensure proper user permissions

2. **File Upload Issues**
   - Check PHP upload limits
   - Verify directory permissions
   - Ensure GD library is installed

3. **Session Problems**
   - Check session save path
   - Verify cookie settings
   - Clear browser cache

4. **Permission Errors**
   - Check file and directory permissions
   - Verify .htaccess configuration
   - Check web server logs



## 📞 Support

For technical support or questions:

1. Check the browser developer console for errors
2. Verify all files are properly uploaded
3. Ensure PHP and MySQL versions meet requirements
4. Check web server error logs
5. Review the troubleshooting section

### **Community Support**
- Report issues on GitHub
- Join developer forums
- Follow best practices
- Share improvements

---

**Built with ❤️ for the tourism industry**

This system is designed to be scalable, secure, and easy to maintain. It can handle small tourism businesses or large-scale tourist information centers with thousands of destinations and users.

The modular architecture allows for easy extension and customization to meet specific business needs. Whether you're running a local tourism board, a travel agency, or a destination management company, this system provides the foundation for a professional online presence.

Happy coding and welcome to the world of digital tourism! 🌍✈️
<img width="1366" height="768" alt="Screenshot (504)" src="https://github.com/user-attachments/assets/82b774e4-f2a0-4440-9354-a81469e0610b" />
<img width="1366" height="768" alt="Screenshot (507)" src="https://github.com/user-attachments/assets/97fe2deb-25b3-41ff-9286-514de6785490" />
<img width="1366" height="768" alt="Screenshot (506)" src="https://github.com/user-attachments/assets/01beec76-c29a-4c6e-a4fd-618a98f694f2" />
<img width="1366" height="768" alt="Screenshot (505)" src="https://github.com/user-attachments/assets/38bc2063-15e5-439e-b464-4f586fc9d0cc" />
<img width="1366" height="768" alt="Screenshot (509)" src="https://github.com/user-attachments/assets/9c258cb0-f85a-4edf-97a7-7e85dfa93e34" />
<img width="1366" height="768" alt="Screenshot (508)" src="https://github.com/user-attachments/assets/5c806931-61f5-4f48-b791-c6d82141fbb9" />

