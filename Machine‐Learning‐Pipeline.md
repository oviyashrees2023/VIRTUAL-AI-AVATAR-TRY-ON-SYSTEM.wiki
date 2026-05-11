# Machine Learning Pipeline

# Feature Extraction

The system extracts:
- Face height
- Face width
- Jaw width
- Forehead width

Generated ratios:

```python
face_height / face_width
jaw_width / face_width
forehead_width / face_width
```

---

# Landmark Detection

MediaPipe FaceMesh detects 468 facial landmarks.

Important landmarks:
- Forehead
- Chin
- Jaw
- Cheeks

---

# Classifier

The project uses Random Forest Classifier.

---

# Why Random Forest?

- High accuracy
- Reduces overfitting
- Good for structured data
- Handles multi-class classification
- Stable predictions