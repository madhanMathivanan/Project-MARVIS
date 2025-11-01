# 🚢 MARVIS - Marine Visual Inspection System

**Marine Visual Inspection System with IMO MEPC.378(80) Compliance**

A comprehensive biofouling and corrosion detection system using YOLOv11 segmentation and ZED Mini stereo camera, optimized for NVIDIA Jetson Orin Nano.

---

## 🎯 Features

### Core Capabilities
- ✅ **Real-time Detection**: Live ZED Mini stereo camera feed with depth-enabled detection
- ✅ **Multi-Input Support**: Upload images (.jpg, .png) and videos (.mp4, .avi, .mov)
- ✅ **YOLOv11 Segmentation**: Advanced detection of biofouling and corrosion (2+ classes)
- ✅ **3D Depth Measurements**: Distance to detected areas using stereo vision
- ✅ **Area Coverage Calculation**: Pixel and cm² measurements

### IMO Compliance (MEPC.378(80) 2023 Guidelines)
- ✅ **SLOF Rating System**: Automatic classification (0-4 scale)
- ✅ **Biosecurity Risk Assessment**: Transfer of invasive aquatic species evaluation
- ✅ **Maintenance Recommendations**: Action required per IMO Table 1
- ✅ **Biofouling Record Book Format**: Export-ready compliance data

### Analytics Dashboard
- 📊 Real-time coverage % timeline
- 📈 SLOF rating progression tracking
- 🔢 Detection count histograms
- 📏 Distance distribution analysis
- 🥧 Class distribution pie charts
- 🗺️ Affected area heatmaps

### AI-Generated Reports
- 📋 Executive summaries
- 📄 Full IMO inspection reports
- 📊 Technical analysis documents
- 📤 Regulatory submission formats

### Inspection Metadata (IMO BFRB Compliant)
- 🚢 Vessel identification
- 👤 Inspector details
- 📍 Location and environmental conditions
- 🎨 Anti-Fouling System (AFS) details
- 📝 Comprehensive notes

---

## 🖥️ Hardware Requirements

### Recommended Setup (Used for Demo)
- **Computer**: NVIDIA Jetson Orin Nano (8GB)
- **Camera**: ZED Mini Stereo Camera
- **Storage**: 32GB+ SD Card or NVMe SSD
- **Power**: 15W+ power supply

### Minimum Requirements
- NVIDIA Jetson Nano/TX2/Xavier/Orin (any variant)
- ZED/ZED Mini/ZED2/ZED2i camera
- 16GB+ storage
- Ubuntu 20.04 or 22.04

---

## 📦 Installation

### 1. Install ZED SDK

```bash
# Download ZED SDK for Jetson from Stereolabs
# https://www.stereolabs.com/developers/release/

# For Jetson Orin Nano with JetPack 5.x:
cd ~/Downloads
chmod +x ZED_SDK_*.run
./ZED_SDK_*.run

# Follow the installer prompts
```

### 2. Install Python Dependencies

```bash
# Create virtual environment (recommended)
python3 -m venv marvis_env
source marvis_env/bin/activate

# Install requirements
pip install --upgrade pip
pip install -r requirements.txt

# Install PyZED (comes with ZED SDK)
cd /usr/local/zed/
python3 get_python_api.py
```

### 3. Install YOLOv11

```bash
# Ultralytics is included in requirements.txt
# But ensure it's properly installed:
pip install ultralytics --upgrade

# Test installation
python3 -c "from ultralytics import YOLO; print('YOLOv11 ready!')"
```

### 4. Prepare Your Model

```bash
# Create models directory
mkdir -p models

# Place your trained YOLOv11 segmentation model
# Expected: models/best.pt (or modify path in app)
```

---

## 🚀 Quick Start

### Running MARVIS

```bash
# Activate environment
source marvis_env/bin/activate

# Run the application
streamlit run marvis_app.py

# Or specify port
streamlit run marvis_app.py --server.port 8501
```

### First Time Setup

1. **Open browser**: Navigate to `http://localhost:8501`
2. **Configure model**: Enter model path in sidebar (default: `models/best.pt`)
3. **Set confidence**: Adjust detection threshold (default: 0.5)
4. **Enable depth**: Check "Enable Depth" for distance measurements
5. **Start inspection**: Click "Start Camera" in Live Camera tab

---

## 📖 User Guide

### Tab 1: 🎥 Live Camera

**Purpose**: Real-time hull inspection with ZED Mini

**How to Use**:
1. Click **"Start Camera"** to begin live feed
2. View real-time detections with colored masks:
   - 🟢 Green = Clean hull
   - 🟠 Orange = Biofouling detected
   - 🔴 Red = Corrosion detected
3. Monitor live metrics:
   - Detection count
   - Biofouling coverage %
   - Corrosion coverage %
   - SLOF rating (0-4)
   - Biosecurity risk level
4. **IMO Badge** shows current compliance status
5. Click **"Stop Camera"** when done
6. Use **"Clear History"** to reset session
7. Use **"Save Session"** to export data

**Tips**:
- Keep camera stable at 0.3-10m from hull
- Ensure good lighting for best results
- Watch FPS counter (aim for >10 FPS)

### Tab 2: 📤 Upload Files

**Purpose**: Process pre-recorded images and videos

**Images**:
1. Click **"Browse files"**
2. Select one or multiple images
3. Click **"Process Images"**
4. View results in expandable panels
5. Each panel shows:
   - Annotated image
   - Detection statistics
   - SLOF rating
   - Maintenance recommendation

**Videos**:
1. Upload video file
2. Set frame sampling rate (process every N frames)
3. Click **"Process Video"**
4. View frame-by-frame analysis
5. Review summary statistics

### Tab 3: 📊 Analysis Dashboard

**Purpose**: Comprehensive inspection analytics

**Metrics Displayed**:
- Total detections across session
- Average biofouling coverage
- Current and peak SLOF ratings
- Average distance to detections
- Inspection duration

**Graphs**:
1. **Coverage Timeline**: Track biofouling progression
2. **SLOF Progression**: See rating changes over time
3. **Detection Count**: Histogram per frame
4. **Distance Distribution**: Depth measurements
5. **Class Distribution**: Pie chart breakdown

**Export Options**:
- **CSV**: Raw data for Excel/analysis
- **JSON**: Complete session summary

### Tab 4: 📋 AI Report

**Purpose**: Generate IMO-compliant inspection reports

**Report Types**:
- Full IMO Inspection Report
- Executive Summary
- Technical Analysis
- Regulatory Submission

**Includes**:
- Executive summary with key findings
- SLOF compliance status
- Biosecurity risk assessment
- Maintenance recommendations
- Cost implications (fuel efficiency)
- Regulatory notes (BWM, AFS Convention)
- Vessel particulars

**How to Generate**:
1. Complete inspection (live or upload)
2. Select report type
3. Choose optional inclusions:
   - Annotated images
   - Analysis graphs
   - Recommendations
4. Click **"Generate AI Report"**
5. Export as PDF or email (coming soon)

### Tab 5: ⚙️ Metadata

**Purpose**: Record IMO Biofouling Record Book data

**Required Information**:

**Vessel Details**:
- Vessel name
- IMO number
- Hull section inspected

**Inspector Information**:
- Inspector name
- Organization
- Inspection location (port/coordinates)

**Environmental Conditions**:
- Water temperature (°C)
- Salinity (PSU)
- Visibility (meters)

**AFS Information**:
- Anti-Fouling System type
- Application date
- Additional notes

**Click "Save Metadata"** to store for reports

---

## 📐 IMO SLOF Rating Scale

Based on **IMO Resolution MEPC.378(80) - 2023 Guidelines**

| Rating | Description | Coverage | Color | Action Required |
|--------|-------------|----------|-------|-----------------|
| **0** | No fouling | 0% | 🟢 Green | None |
| **1** | Microfouling only | <1% (biofilm) | 🟢 Green | Proactive cleaning |
| **2** | Light macrofouling | 1-15% | 🟡 Yellow | Reactive cleaning + capture |
| **3** | Medium macrofouling | 16-40% | 🟠 Orange | Reactive cleaning + capture |
| **4** | Heavy macrofouling | 41-100% | 🔴 Red | Immediate cleaning + capture |

### Simplified SLOF (0-2 Scale)

| SLoF | Description | IMO Equivalent |
|------|-------------|----------------|
| **0** | Clean/Biofilm | Rating 0-1 |
| **1** | Light fouling | Rating 2 |
| **2** | Heavy fouling | Rating 3-4 |

---

## 🎓 Demo Presentation Tips

### Before Your Presentation

1. **Test Everything**:
   ```bash
   # Check ZED camera
   /usr/local/zed/tools/ZED_Explorer
   
   # Test GPU
   nvidia-smi
   
   # Verify model loads
   python3 -c "from ultralytics import YOLO; model = YOLO('models/best.pt')"
   ```

2. **Prepare Sample Data**:
   - Have 3-5 test images ready
   - Pre-record a short video clip
   - Save a sample session JSON

3. **Pre-fill Metadata**:
   - Enter vessel details in advance
   - Prepare AFS information
   - Have notes ready

### During Presentation

**Suggested Flow** (10-15 minutes):

1. **Introduction** (2 min)
   - Show title slide: MARVIS system
   - Explain IMO compliance importance
   - Overview of features

2. **Live Demo** (4 min)
   - Tab 1: Start live camera
   - Show real-time detection
   - Highlight SLOF rating
   - Demonstrate depth measurements
   - Stop camera and show metrics

3. **Upload Demo** (2 min)
   - Tab 2: Upload pre-prepared images
   - Process quickly
   - Show batch results

4. **Analytics** (3 min)
   - Tab 3: Display dashboard
   - Walk through each graph
   - Explain trends
   - Export CSV

5. **Reports** (2 min)
   - Tab 4: Generate AI report
   - Highlight IMO compliance
   - Show maintenance recommendations

6. **Q&A** (2 min)
   - Tab 5: Show metadata system
   - Discuss IMO guidelines
   - Answer questions

### Troubleshooting During Demo

**Camera won't start**:
```bash
# Check camera connection
ls /dev/video*

# Restart ZED daemon
sudo systemctl restart zed.service
```

**Model loading slow**:
- Pre-load model before starting
- Use GPU mode (check sidebar)
- Reduce confidence threshold

**Low FPS**:
- Disable depth if not needed
- Close other applications
- Reduce camera resolution in code (VGA→WVGA)

---

## 🔧 Configuration

### Model Settings
- **Path**: Location of YOLOv11 .pt file
- **Confidence**: 0.0-1.0 (default 0.5)
- Higher = fewer false positives
- Lower = more detections

### Camera Settings
- **Depth**: Enable for distance measurements
- **FPS Display**: Show frame rate counter
- **Resolution**: Modify in code (VGA recommended for Jetson)

### Class Colors
Customize detection colors:
```python
class_colors = {
    'clean': (0, 255, 0),      # Green
    'biofouling': (255, 165, 0),  # Orange
    'corrosion': (255, 0, 0),     # Red
}
```

---

## 📊 Data Export Formats

### CSV Export
```csv
Frame,Detections,Coverage_%,SLOF_Rating
0,3,8.5,2
1,4,12.3,2
2,5,15.8,2
```

### JSON Session Export
```json
{
  "metadata": {
    "vessel_name": "MV Example",
    "imo_number": "IMO 1234567",
    "inspector_name": "John Doe",
    "inspection_location": "Port of Singapore"
  },
  "detection_history": [3, 4, 5, ...],
  "coverage_history": [8.5, 12.3, 15.8, ...],
  "slof_history": [2, 2, 2, ...]
}
```

---

## 🐛 Troubleshooting

### Common Issues

**1. ImportError: No module named 'pyzed'**
```bash
# Reinstall PyZED
cd /usr/local/zed/
python3 get_python_api.py
```

**2. CUDA out of memory**
```bash
# Free GPU memory
sudo systemctl restart nvargus-daemon
# Reduce batch size or image resolution
```

**3. Camera permission denied**
```bash
# Add user to video group
sudo usermod -aG video $USER
# Log out and back in
```

**4. Streamlit connection error**
```bash
# Check firewall
sudo ufw allow 8501/tcp

# Or use different port
streamlit run marvis_app.py --server.port 8080
```

---

## 🚀 Performance Optimization

### For Jetson Orin Nano

1. **Enable MAX Performance Mode**:
   ```bash
   sudo nvpmodel -m 0
   sudo jetson_clocks
   ```

2. **Monitor Resources**:
   ```bash
   # Watch GPU/CPU usage
   tegrastats
   
   # Check temperature
   watch -n 1 'cat /sys/devices/virtual/thermal/thermal_zone*/temp'
   ```

3. **Optimize Model**:
   ```python
   # Export to TensorRT for faster inference
   from ultralytics import YOLO
   model = YOLO('models/best.pt')
   model.export(format='engine')  # TensorRT
   ```

---

## 📚 References

### IMO Guidelines
- **MEPC.378(80)**: 2023 Guidelines for the Management of Biofouling
- **BWM Convention**: Ballast Water Management
- **AFS Convention**: Anti-Fouling Systems

### Technical Documentation
- [ZED SDK Documentation](https://www.stereolabs.com/docs/)
- [YOLOv11 Documentation](https://docs.ultralytics.com/)
- [Streamlit Documentation](https://docs.streamlit.io/)

---

## 👥 Support

For university project demonstration support:
- Test all features 24 hours before presentation
- Have backup: screenshots, video recordings
- Prepare printed report samples
- Keep USB drive with:
  - Installation files
  - Sample data
  - PDF reports

---

## 📄 License

This project is for educational/research purposes.

---

## ✅ Pre-Presentation Checklist

- [ ] ZED SDK installed and tested
- [ ] Python environment activated
- [ ] Model file in `models/best.pt`
- [ ] Camera connected and recognized
- [ ] GPU mode working (check nvidia-smi)
- [ ] Streamlit starts without errors
- [ ] Sample images prepared
- [ ] Sample video prepared
- [ ] Metadata pre-filled
- [ ] Internet connection (optional, for updates)
- [ ] Backup: screenshots of each tab
- [ ] Backup: sample CSV/JSON exports
- [ ] Backup: generated PDF report
- [ ] Power supply and cables checked
- [ ] Display connection tested
- [ ] Audio (if presenting verbally) tested

**Good luck with your presentation! 🚢🎓**
# Project-MARVIS
# Project-MARVIS
