# AppSense: Intelligent Duplicate Finder & Auto-Categorizer

## Overview

AppSense is a powerful web application that uses advanced AI algorithms to detect duplicate files across different formats and automatically categorize your files. The application now includes a complete authentication system with MongoDB integration.

## Features

### 🔐 Authentication System
- **User Registration**: Create new accounts with username, email, and password
- **Secure Login**: Password encryption using BCrypt
- **MongoDB Integration**: User data stored in MongoDB Atlas
- **Session Management**: Automatic session handling with Spring Security

### 🧠 AI-Powered Duplicate Detection
- **Multi-Algorithm Detection**: SHA-256, ssdeep, Jaccard, Cosine, Levenshtein
- **Content-Based Analysis**: File content analysis beyond just names
- **Cross-Format Detection**: Detect duplicates across different file formats
- **Enhanced Video Analysis**: Advanced video similarity detection
- **Audio Fingerprinting**: Smart music file duplicate detection

### 📁 Smart File Categorization
- **Automatic Organization**: Categorize files by type (photos, documents, videos, music, archives, applications)
- **Custom Categories**: User-defined categorization rules
- **Batch Processing**: Process entire directories efficiently

### 🎨 Modern UI/UX
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Attractive Interface**: Modern gradient backgrounds and animations
- **Intuitive Navigation**: Easy-to-use navigation with logout functionality
- **Real-time Feedback**: Live statistics and progress indicators

## Technology Stack

### Backend
- **Spring Boot 3.2.5**: Main application framework
- **Spring Security**: Authentication and authorization
- **Spring Data MongoDB**: MongoDB integration
- **Spring Data JPA**: Database operations
- **Thymeleaf**: Server-side templating
- **H2 Database**: In-memory database for file data
- **MongoDB Atlas**: Cloud database for user authentication

### Frontend
- **Bootstrap 5.3.0**: CSS framework
- **Font Awesome 6.0**: Icons
- **Custom CSS**: Advanced animations and styling
- **JavaScript**: Interactive features

## Database Configuration

### MongoDB (User Authentication)
```properties
spring.data.mongodb.uri=mongodb+srv://sethu:1234@cluster0.dbntwx8.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
spring.data.mongodb.database=appsense_users
```

### H2 Database (File Data)
```properties
spring.datasource.url=jdbc:h2:mem:appdb;DB_CLOSE_DELAY=-1
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
```

## Getting Started

### Prerequisites
- Java 17 or higher
- Maven 3.6 or higher
- MongoDB Atlas account (for user authentication)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd IBM_Hackerthon
   ```

2. **Configure MongoDB**
   - Update the MongoDB URI in `application.properties` with your own connection string
   - Ensure your MongoDB Atlas cluster is accessible

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

4. **Access the application**
   - Open your browser and navigate to `http://localhost:8080`
   - You'll be redirected to the login page
   - Create a new account or login with existing credentials

## Usage

### Authentication Flow
1. **First Visit**: Redirected to `/login`
2. **Registration**: Click "Create Account" to register
3. **Login**: Use your credentials to access the application
4. **Dashboard**: Access the main application features
5. **Logout**: Use the logout button in the navigation bar

### File Scanning
1. **Navigate to Home**: After login, you'll see the main dashboard
2. **Enter Directory Path**: Specify the directory you want to scan
3. **Enable Categorization** (Optional): Choose file categories to organize
4. **Launch Scan**: Click "Launch Intelligent Scan"
5. **View Results**: See detected duplicates and file organization

### Duplicate Management
1. **View Duplicates**: Navigate to the "Duplicates" page
2. **Select Files**: Choose which duplicates to remove
3. **Bulk Actions**: Use "Select All" for batch operations
4. **Safe Deletion**: Confirmation modal prevents accidental deletions

## Security Features

### Password Security
- **BCrypt Encryption**: Passwords are hashed using BCrypt
- **Minimum Requirements**: 6+ character passwords
- **Validation**: Email format and username uniqueness validation

### Session Management
- **Spring Security**: Robust session handling
- **CSRF Protection**: Built-in CSRF protection
- **Secure Headers**: Automatic security headers

### Data Protection
- **MongoDB Security**: Cloud database with built-in security
- **Input Validation**: Comprehensive input validation
- **Error Handling**: Secure error messages

## API Endpoints

### Authentication
- `GET /` - Redirects to login
- `GET /login` - Login page
- `POST /login` - Process login
- `GET /signup` - Registration page
- `POST /register` - Process registration
- `POST /logout` - Logout user

### Application
- `GET /index` - Main dashboard
- `POST /scan` - Scan directory for duplicates
- `GET /duplicates` - View duplicate files
- `POST /remove` - Remove selected duplicates

## File Types Supported

### Audio Files
- MP3, WAV, FLAC, AAC, OGG, WMA, M4A

### Video Files
- MP4, AVI, MOV, MKV, WMV, FLV, WebM, TS, MTS, DIVX, XVID, H264, H265, HEVC, AVC, MPG, MPEG, RM, RMVB, SWF, F4V

### Image Files
- JPG, JPEG, PNG, GIF, BMP, TIFF, WebP

### Document Files
- DOC, DOCX, PDF, TXT, RTF, ODT, Pages

### Archive Files
- ZIP, RAR, 7Z, TAR, GZ, BZ2

### Application Files
- EXE, MSI, APK, JAR, DMG, DEB, RPM

## Advanced Features

### AI-Powered Detection
- **Multiple Algorithms**: Combines various similarity algorithms
- **Adaptive Thresholds**: Different thresholds for different file types
- **Content Analysis**: Deep content-based similarity detection
- **Cross-Format Detection**: Detects duplicates across different formats

### Performance Optimizations
- **Parallel Processing**: Multi-threaded file scanning
- **Intelligent Caching**: Cached results for faster subsequent scans
- **Memory Management**: Efficient memory usage for large directories
- **Progress Tracking**: Real-time progress indicators

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Verify your MongoDB URI is correct
   - Check network connectivity
   - Ensure MongoDB Atlas cluster is running

2. **Login Issues**
   - Verify username and password
   - Check if account exists
   - Clear browser cache and cookies

3. **File Scanning Errors**
   - Verify directory path exists
   - Check file permissions
   - Ensure sufficient disk space

### Debug Endpoints
- `GET /debug` - View application debug information
- `GET /test` - Simple test page

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

---

**AppSense** - Making file management intelligent and secure. 