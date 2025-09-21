# Plate Vision ALPR

Plate Vision ALPR (Automatic License Plate Recognition) is a project designed to detect and recognize license plates from images or video streams. This solution combines machine learning, a database, and a web-based interface for user interaction.

## Features

- **License Plate Detection**: Detect license plates in images or video frames using advanced algorithms.
- **Character Recognition**: Recognize and process license plate characters using machine learning models.
- **Web Interface**: User-friendly web interface for uploading images/videos and viewing results.
- **Database Integration**: Store recognized license plate data for future reference.

## Project Structure

- **Core Functionality**:
  - `license_plate_detector.py`: Handles license plate detection.
  - `anpr_model.py`, `anpr_cnn_model.py`, `advanced_anpr.py`: Machine learning models for character recognition.
  - `improved_license_plate_detector.py`: Enhanced detection logic.

- **Application**:
  - `app.py` and `main.py`: Entry points for the application.

- **Database**:
  - `instance/license_plates.db`: Stores recognized license plate data.

- **Web Interface**:
  - `templates/`: HTML files for the user interface.
  - `static/`: CSS and JavaScript files for styling and interactivity.

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/elan026/Plate-Vision-ALPR-.git
   ```

2. Navigate to the project directory:
   ```bash
   cd Plate-Vision-ALPR-
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:
   ```bash
   python app.py
   ```

5. Open your browser and go to `http://localhost:5000` to access the web interface.

## Requirements

- Python 3.8+
- Flask
- OpenCV
- TensorFlow/Keras
- SQLite

## Contributing

Contributions are welcome! Please fork the repository and create a pull request with your changes.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

Feel free to explore and enhance Plate Vision ALPR!