# 🧮 Calculator Project

A sophisticated **REST API** built with Flask, demonstrating advanced Python design patterns and best practices for code organization and maintainability.

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Technologies](#-technologies)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Testing](#-testing)
- [Error Handling](#-error-handling)
- [Design Patterns](#-design-patterns)

## ✨ Features

- 🔢 **Three Calculator Implementations** - Different computation strategies with complex mathematical operations
- 🏭 **Factory Pattern** - Centralized object creation for each calculator type
- 📊 **NumPy Integration** - Efficient numerical operations and data handling
- ✅ **Input Validation** - Comprehensive request validation with meaningful error messages
- 🛡️ **Error Handling** - Custom HTTP exceptions (400, 422) for better error responses
- 🧪 **Unit Tests** - Full test coverage with Pytest
- 🎯 **Clean Code** - SOLID principles and separation of concerns
- 🔌 **Driver Interface Pattern** - Abstracted interface for extensible driver handlers

## 🏗️ Architecture

This project follows **Clean Architecture** principles with clear separation of concerns:

```
REST API (Flask)
    ↓
Routes (Calculators Endpoint)
    ↓
Factory Pattern (Calculator Creation)
    ↓
Calculator Implementations (Business Logic)
    ↓
Drivers (NumPy Handler)
    ↓
Error Controllers (Validation & Error Handling)
```

### Key Design Patterns Implemented

| Pattern | Purpose | Location |
|---------|---------|----------|
| **Factory Pattern** | Creates calculator instances | `src/main/factories/` |
| **Interface/Protocol** | Defines driver contracts | `src/drivers/interfaces/` |
| **Controller Pattern** | Handles HTTP requests | Routes and Calculators |
| **Error Handling** | Custom exception hierarchy | `src/errors/` |

## 🛠️ Technologies

- **Python 3.x** - Core language
- **Flask** - Web framework for REST API
- **NumPy** - Numerical computations
- **Pytest** - Testing framework
- **HTTP** - RESTful API standards

## 📦 Installation

### Prerequisites

- Python 3.8+
- pip package manager

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/calc_project.git
   cd calc_project
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Usage

### Starting the Server

```bash
python run.py
```

The API server will start on `http://0.0.0.0:3000`

### Making Requests

The server exposes calculator endpoints that accept POST requests with a JSON body containing a number.

Example request:
```bash
curl -X POST http://localhost:3000/calculators \
  -H "Content-Type: application/json" \
  -d '{"calculator": 1, "number": 100}'
```

## 📁 Project Structure

```
calc_project/
├── src/
│   ├── calculators/           # Calculator implementations & tests
│   │   ├── calculator_1.py    # First calculator strategy
│   │   ├── calculator_2.py    # Second calculator strategy
│   │   ├── calculator_3.py    # Third calculator strategy
│   │   └── *_test.py          # Unit tests for each calculator
│   ├── drivers/               # Driver implementations
│   │   ├── numpy_handler.py   # NumPy integration
│   │   └── interfaces/        # Driver interfaces/contracts
│   ├── errors/                # Error handling
│   │   ├── http_bad_request.py         # 400 HTTP Exception
│   │   ├── http_unprocessable_entity.py # 422 HTTP Exception
│   │   └── error_controller.py         # Error management
│   └── main/                  # Core application
│       ├── factories/         # Factory pattern implementations
│       │   ├── calculator1_factory.py
│       │   ├── calculator2_factory.py
│       │   └── calculator3_factory.py
│       ├── routes/            # API endpoints
│       │   └── calculators.py
│       └── server/            # Flask app setup
│           └── server.py
├── requirements.txt           # Python dependencies
├── run.py                     # Application entry point
└── README.md                  # This file
```

## 🔌 API Endpoints

### POST /calculators

Performs calculation based on the provided strategy and number.

**Request Body:**
```json
{
  "calculator": 1,
  "number": 50.5
}
```

**Response (Success - 200):**
```json
{
  "data": {
    "Calculator": 1,
    "result": 42.15
  }
}
```

**Response (Error - 422):**
```json
{
  "error": "Body is malformed"
}
```

## 🧪 Testing

Run the test suite using Pytest:

```bash
pytest
```

Or for verbose output:
```bash
pytest -v
```

Each calculator has dedicated test files:
- `src/calculators/calculator_1_test.py`
- `src/calculators/calculator_2_test.py`
- `src/calculators/calculator_3_test.py`

## 🛡️ Error Handling

The project implements custom HTTP exceptions:

- **400 Bad Request** (`HttpBadRequest`) - Invalid request format
- **422 Unprocessable Entity** (`HttpUnprocessableEntity`) - Validation errors

Errors are controlled through `error_controller.py` for consistent response formatting.

## 🎯 Design Patterns

### 1. Factory Pattern
Creates calculator instances based on type, encapsulating object creation logic.

```python
# Usage in factories
calculator = CalculatorFactory.create(calculator_type)
```

### 2. Interface/Protocol Pattern
Defines contracts for drivers, allowing flexible implementation swapping.

```python
# Driver interface ensures consistent behavior
class DriverHandlerInterface:
    def handle(self, data): ...
```

### 3. Separation of Concerns
- **Calculators** - Pure business logic
- **Routes** - HTTP handling
- **Factories** - Object creation
- **Drivers** - External integrations
- **Errors** - Error management

## 📝 Code Quality

- ✅ Type hints for better code clarity
- ✅ Private methods (name mangling with `__`)
- ✅ Comprehensive error handling
- ✅ Clean, readable code structure
- ✅ SOLID principles adherence
- ✅ Full test coverage

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For issues or questions, please open an issue on GitHub.

---

Made with ❤️ and 🐍 Python  by Mauriício Augusto
Inspired by Rocketseat's Design Patterns Course

