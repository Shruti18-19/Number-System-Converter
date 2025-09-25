# Name : Shruti Balu Gaikwad
# RollNo : T51029 
# Div : A
# Project Topic : Number System COnverter
# Convertify - Number System Converter

A comprehensive web application for converting between different number systems (binary, octal, decimal, hexadecimal) and performing arithmetic and logical operations. Built with Flask backend and Vue.js frontend, featuring user authentication, history tracking, and a modern responsive interface.

## Features

- **User Authentication**: Register and login with email or mobile number
- **Number System Conversions**: Convert between binary, octal, decimal, and hexadecimal
- **Arithmetic Operations**: Perform addition, subtraction, multiplication, and division across different number bases
- **Logical Operations**: Binary operations including AND, OR, XOR, and NOT
- **History Tracking**: Keep track of all your conversions and operations
- **Favorites System**: Save frequently used conversions for quick access
- **User Profiles**: Manage your account with profile pictures and statistics
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Real-time Updates**: Dynamic interface with Vue.js for smooth user experience

## Installation

### Prerequisites

- Python 3.8 or higher
- MongoDB (local installation or MongoDB Atlas cloud)
- pip (Python package manager)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd number-system-converter
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   Create a `.env` file in the root directory with the following content:
   ```
   MONGO_URI=mongodb://localhost:27017/
   ```
   Replace `mongodb://localhost:27017/` with your MongoDB connection string if using MongoDB Atlas or a different setup.

5. **Initialize the database**
   Ensure MongoDB is running and accessible with the provided URI.

## Usage

### Running the Application

1. **Start the Flask server**
   ```bash
   python app.py
   ```

2. **Access the application**
   Open your web browser and navigate to `http://localhost:5000`

### How to Use

1. **Registration/Login**
   - Create a new account or log in with existing credentials
   - Use either email or mobile number for authentication

2. **Number Conversion**
   - Go to the Dashboard
   - Enter the number you want to convert
   - Select the source and target number bases
   - Click "Convert" to see the result

3. **Arithmetic Operations**
   - Navigate to the Operations page
   - Select "Arithmetic" tab
   - Enter two operands with their respective bases
   - Choose the operation (+, -, *, /)
   - Select the result base
   - Click "Calculate"

4. **Logical Operations**
   - Navigate to the Operations page
   - Select "Logical" tab
   - Enter binary numbers for logical operations
   - Choose from AND, OR, XOR, or NOT operations
   - Click "Calculate"

5. **Managing History and Favorites**
   - View your conversion history on the History page
   - Star items to add them to Favorites
   - Clear history or delete individual items as needed

6. **Profile Management**
   - Update your profile picture
   - Change your password
   - View your conversion statistics

## API Endpoints

The application provides RESTful API endpoints for all major functionalities:

### Authentication
- `POST /api/register` - Register a new user
- `POST /api/login` - User login

### Conversions and Operations
- `POST /api/calculate` - Perform arithmetic calculations
- `POST /api/logical-operations` - Perform logical operations

### History and Favorites
- `POST /api/history` - Add entry to history
- `GET /api/history/<user_id>` - Get user's history
- `DELETE /api/history/<user_id>` - Clear user's history
- `DELETE /api/history/item/<history_id>` - Delete specific history item
- `POST /api/favorites` - Toggle favorite status
- `GET /api/favorites/<user_id>` - Get user's favorites

### Profile Management
- `GET /api/profile/<user_id>` - Get user profile
- `PUT /api/profile/<user_id>` - Update user profile
- `POST /api/profile/picture` - Upload profile picture

## Project Structure

```
number-system-converter/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── README.md             # This file
├── static/               # Static files
│   ├── script.js        # Vue.js frontend logic
│   ├── style.css        # Custom styles
│   └── uploads/         # User uploaded files
└── templates/           # HTML templates
    └── index.html      # Main application template
```

## Technologies Used

- **Backend**: Flask (Python web framework)
- **Database**: MongoDB (NoSQL database)
- **Frontend**: Vue.js (Progressive JavaScript framework)
- **Styling**: Bootstrap 5 (CSS framework)
- **Authentication**: bcrypt (Password hashing)
- **HTTP Client**: Axios (For API requests)
- **CORS Support**: Flask-CORS
- **Environment Management**: python-dotenv

## Contributing

We welcome contributions to Convertify! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow PEP 8 style guidelines for Python code
- Use meaningful variable and function names
- Add comments for complex logic
- Test your changes thoroughly
- Update this README if you add new features

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/your-username/number-system-converter/issues) page
2. Create a new issue with detailed description
3. Contact the maintainers

## Acknowledgments

- Built with [Flask](https://flask.palletsprojects.com/)
- Frontend powered by [Vue.js](https://vuejs.org/)
- Styled with [Bootstrap](https://getbootstrap.com/)
- Icons from [Font Awesome](https://fontawesome.com/)

---

**Happy Converting!** 🎯
