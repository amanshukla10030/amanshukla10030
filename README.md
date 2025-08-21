# TechCorp Solutions - IT Company Website

A modern, responsive website for an IT company built with Spring Boot, featuring a professional design and comprehensive functionality.

## 🚀 Features

### Core Features
- **Responsive Design**: Mobile-first approach with Bootstrap 5
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Contact Form**: Functional contact form with validation
- **Database Integration**: H2 database with JPA for storing contact messages
- **Multiple Pages**: Home, About, Services, Portfolio, Contact, and Careers

### Pages Overview
1. **Home Page**: Hero section, services overview, company highlights, and contact form
2. **About Page**: Company story, values, team members, and statistics
3. **Services Page**: Detailed service offerings, pricing plans, and process overview
4. **Portfolio Page**: Project showcase with filtering capabilities and client testimonials
5. **Contact Page**: Contact information, contact form, and business hours
6. **Careers Page**: Job listings, company benefits, and application form

## 🛠️ Technology Stack

### Backend
- **Spring Boot 3.2.0**: Main framework
- **Spring Data JPA**: Database operations
- **Spring Validation**: Form validation
- **H2 Database**: In-memory database for development
- **Thymeleaf**: Server-side templating engine

### Frontend
- **Bootstrap 5.3.0**: CSS framework for responsive design
- **Font Awesome 6.4.0**: Icon library
- **Google Fonts (Poppins)**: Typography
- **Vanilla JavaScript**: Interactive features

### Development Tools
- **Maven**: Build tool and dependency management
- **Spring Boot DevTools**: Development convenience
- **H2 Console**: Database management interface

## 📁 Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── techcompany/
│   │           ├── ItCompanyWebsiteApplication.java
│   │           ├── controller/
│   │           │   └── HomeController.java
│   │           ├── model/
│   │           │   └── ContactMessage.java
│   │           ├── repository/
│   │           │   └── ContactMessageRepository.java
│   │           └── service/
│   │               └── ContactService.java
│   └── resources/
│       ├── application.properties
│       └── templates/
│           ├── index.html
│           ├── about.html
│           ├── services.html
│           ├── portfolio.html
│           ├── contact.html
│           └── careers.html
└── test/
    └── java/
        └── com/
            └── techcompany/
                └── ItCompanyWebsiteApplicationTests.java
```

## 🚀 Getting Started

### Prerequisites
- Java 17 or higher
- Maven 3.6 or higher

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd it-company-website
   ```

2. **Build the project**
   ```bash
   mvn clean install
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - Main website: http://localhost:8080
   - H2 Database Console: http://localhost:8080/h2-console
     - JDBC URL: `jdbc:h2:mem:testdb`
     - Username: `sa`
     - Password: `password`

## 📱 Pages and Features

### Home Page (`/`)
- Hero section with call-to-action buttons
- Services overview with icons and descriptions
- Company highlights and statistics
- Contact form integration

### About Page (`/about`)
- Company story and mission
- Core values with icons
- Team member profiles
- Company statistics

### Services Page (`/services`)
- Detailed service offerings
- Pricing plans with features
- Development process overview
- Service categories

### Portfolio Page (`/portfolio`)
- Project showcase with filtering
- Technology tags for each project
- Client testimonials
- Interactive portfolio grid

### Contact Page (`/contact`)
- Contact information cards
- Functional contact form with validation
- Business hours
- Map placeholder for location

### Careers Page (`/careers`)
- Job listings with detailed descriptions
- Company benefits and culture
- Application form modal
- Career opportunities

## 🎨 Design Features

### Color Scheme
- Primary: `#2563eb` (Blue)
- Secondary: `#1e40af` (Dark Blue)
- Text Dark: `#1f2937`
- Text Light: `#6b7280`
- Background Light: `#f8fafc`

### Typography
- Font Family: Poppins (Google Fonts)
- Weights: 300, 400, 500, 600, 700

### Responsive Design
- Mobile-first approach
- Bootstrap 5 grid system
- Custom CSS for enhanced styling
- Smooth animations and transitions

## 🔧 Configuration

### Application Properties
The application uses the following key configurations:

```properties
# Server Configuration
server.port=8080

# Database Configuration (H2)
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=password

# JPA Configuration
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=true

# Thymeleaf Configuration
spring.thymeleaf.cache=false
```

## 📊 Database Schema

### ContactMessage Entity
```sql
CREATE TABLE contact_messages (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(255) NOT NULL,
    subject VARCHAR(100) NOT NULL,
    message TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 🧪 Testing

Run the tests using:
```bash
mvn test
```

## 🚀 Deployment

### Local Development
```bash
mvn spring-boot:run
```

### Production Build
```bash
mvn clean package
java -jar target/it-company-website-0.0.1-SNAPSHOT.jar
```

### Docker Deployment
```dockerfile
FROM openjdk:17-jdk-slim
COPY target/it-company-website-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## 🔮 Future Enhancements

### Planned Features
- [ ] Blog/News section
- [ ] Admin panel for content management
- [ ] Email integration for contact form
- [ ] Real-time chat support
- [ ] Multi-language support
- [ ] SEO optimization
- [ ] Google Analytics integration
- [ ] Social media integration
- [ ] Newsletter subscription
- [ ] Project case studies

### Technical Improvements
- [ ] PostgreSQL database for production
- [ ] Redis caching
- [ ] CDN integration
- [ ] Image optimization
- [ ] Performance monitoring
- [ ] Security enhancements
- [ ] API documentation
- [ ] Unit and integration tests

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

- **Developer**: Created with ❤️ using Spring Boot
- **Design**: Modern, responsive design with Bootstrap 5
- **Icons**: Font Awesome 6.4.0
- **Fonts**: Google Fonts (Poppins)

## 📞 Support

For support and questions:
- Email: info@techcorp.com
- Phone: +1 (555) 123-4567
- Website: http://localhost:8080

---

**TechCorp Solutions** - Empowering businesses with innovative technology solutions.
