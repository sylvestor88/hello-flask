# Hello Flask

A simple Flask REST API application that provides a greeting endpoint.

## Features

- Lightweight Flask web application
- RESTful API endpoint
- JSON response format
- Docker support for containerized deployment
- Development server with hot reload

## Prerequisites

- Python 3.x
- pip (Python package manager)
- Docker (optional, for containerized deployment)

## Installation

### Local Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd hello-flask
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the application:
```bash
python app.py
```

The application will start on `http://0.0.0.0:5443`

### Docker Setup

1. Build the Docker image:
```bash
docker build -t hello-flask .
```

2. Run the container:
```bash
docker run -p 5443:5443 hello-flask
```

## API Endpoints

### GET /hello

Returns a greeting message in JSON format.

**Request:**
```bash
curl http://localhost:5443/hello
```

**Response:**
```json
{
  "msg": "Hello from Flask App"
}
```

**Status Code:** 200 OK

## Project Structure

```
hello-flask/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── Dockerfile         # Docker configuration
└── README.md          # Project documentation
```

## Development

The application runs in debug mode by default for development purposes. This enables:
- Hot reload on code changes
- Detailed error messages
- Interactive debugger

**Important:** Do not set `debug=True` in production environments.

## Configuration

- **Host:** 0.0.0.0 (accessible from any network interface)
- **Port:** 5443
- **Debug Mode:** Enabled (development only)

## Technologies Used

- [Flask](https://flask.palletsprojects.com/) - Lightweight WSGI web application framework

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Built with Flask and ❤️
