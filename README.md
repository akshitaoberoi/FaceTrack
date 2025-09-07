# FaceTrack - Smart Attendance System

A modern face recognition-based attendance system built with Python, OpenCV, and CustomTkinter.

## 🚀 Features

- **Student Registration**: Register students with photos using webcam
- **Face Recognition**: Automatic face detection and recognition
- **Attendance Marking**: Real-time attendance marking with face recognition
- **Dashboard**: View attendance statistics and student information
- **Database Storage**: SQLite database for student and attendance data
- **Modern UI**: Beautiful, responsive interface using CustomTkinter

## 📋 Prerequisites

Before running the application, make sure you have the following installed:

```bash
pip install opencv-python
pip install customtkinter
pip install pillow
pip install numpy
```

## 🛠️ Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install the required dependencies (see Prerequisites)
4. Run the application:

```bash
python main.py
```

## 📖 How to Use

### 1. Register Students

1. Click on **"Register Student"** in the sidebar
2. Fill in the student details:
   - Full Name
   - Roll Number/ID
   - Department
3. Click **"Capture 50 Face Images"** to capture multiple face images for training
4. Click **"Register Student"** to save the student information
5. Click **"Train Model"** to train the face recognition model

### 2. Mark Attendance

1. Click on **"Take Attendance"** in the sidebar
2. Click **"Capture & Recognize"** to take a single photo and recognize the face
3. The system will show a popup with the recognition result
4. If recognized, attendance will be marked automatically
5. View the attendance records list on the right side
6. The camera will close automatically after marking attendance

### 3. View Dashboard

1. Click on **"Dashboard"** to view:
   - Total number of students
   - Today's attendance count
   - Absent students count

### 4. Project Management

1. Click on **"Settings"** to access:
   - **Clean Duplicates**: Remove duplicate attendance records
   - **Clear All Data**: Clear all database records and files
   - **Reset Project**: Complete project reset to initial state

## 🔧 System Architecture

```
FaceTrack/
├── main.py                 # Main application entry point
├── UI.py                   # GUI interface using CustomTkinter
├── logic/
│   ├── auth.py            # Face recognition and authentication
│   ├── camera.py          # Camera operations and face capture
│   ├── database.py        # Database schema setup
│   ├── db_ops.py          # Database operations
│   └── training.py        # Face recognition model training
├── data/
│   ├── images/            # Student photos
│   ├── attendance/        # Attendance records
│   └── facetrack.db       # SQLite database
└── trainer.yml            # Trained face recognition model
```

## 🐛 Troubleshooting

### Common Issues

1. **Camera not working**: Make sure your webcam is connected and not being used by another application
2. **Face recognition not working**: Ensure you have trained the model after registering students
3. **Database errors**: The system will automatically create the database on first run
4. **Import errors**: Make sure all required packages are installed

### Testing the System

Run the test script to verify everything is working:

```bash
python test_system.py
```

This will test:
- Database connectivity
- Camera functionality
- Training system

## 📝 Database Schema

### Students Table
- `id`: Primary key
- `name`: Student's full name
- `roll`: Roll number/ID (unique)
- `department`: Department name
- `email`: Email address
- `phone`: Phone number
- `photo_path`: Path to student's photo

### Attendance Table
- `id`: Primary key
- `student_id`: Foreign key to students table
- `timestamp`: When attendance was marked
- `status`: 'Present' or 'Absent'

## 🔄 Workflow

1. **Setup**: Install dependencies and run the application
2. **Registration**: Register students with their photos
3. **Training**: Train the face recognition model
4. **Attendance**: Use face recognition to mark attendance
5. **Monitoring**: View attendance statistics on the dashboard

## 🎯 Key Features Explained

### Face Recognition
- Uses OpenCV's LBPH (Local Binary Patterns Histograms) face recognizer
- Requires training with 50 face images per student for better accuracy
- Single capture mode for attendance marking

### Traditional Workflow
- Capture 50 face images during registration for training
- Single photo capture for attendance marking
- Popup confirmation for successful recognition
- Automatic attendance record updates

### Data Management
- SQLite database for reliable data storage
- Automatic backup of student photos
- Export functionality for attendance records

## 🚨 Important Notes

- Make sure to train the model after registering new students
- The system works best with good lighting conditions
- Each student needs 50 clear, front-facing photos for training
- The face recognition accuracy depends on the quality of training images
- Use the traditional workflow: Register → Train → Mark Attendance

## 📞 Support

If you encounter any issues or need help, please check the troubleshooting section or create an issue in the repository.

## 🔄 Recent Updates

The system now uses the traditional face recognition workflow:
- ✅ Modified registration to capture 50 face images per student
- ✅ Changed attendance to single capture mode with popup confirmation
- ✅ Added attendance records list view
- ✅ Updated UI for traditional workflow approach
- ✅ Fixed database schema compatibility
- ✅ Improved error handling and user feedback
- ✅ Added duplicate attendance prevention
- ✅ Implemented complete project reset functionality
- ✅ Fixed camera management - automatic release after use

---

**FaceTrack Smart Attendance System** - Making attendance tracking simple and efficient! 🎓
