
# 😷 MaskVision AI – Smart Face Mask Detection System

**Detect. Identify. Protect.**

MaskVision AI is a simple, responsive, and browser-based **AI-powered Face Mask Detection Web Application** developed by Aruthra.

This application uses a webcam and a machine learning model trained using Google Teachable Machine to detect whether a person is wearing a face mask, not wearing a mask, or wearing a mask improperly.

The system performs real-time predictions directly in the browser using TensorFlow.js without requiring a separate backend server.

---

## 🚀 Features

- 🎥 Real-time webcam input
- 🧠 AI-powered face mask detection
- 😷 Mask On detection
- 🙅 No Mask detection
- 😐 Improper Mask detection
- 🧾 Prediction labels with confidence probabilities
- ⚡ Real-time image classification
- 🎨 Simple and attractive user interface
- 🌐 Browser-based application
- 💻 No separate backend required

---

## 📸 Live Demo

Try the application here:

🔗 https://aruthra07.github.io/MaskVision/

---

## 🛠️ Technologies Used

- HTML5 – Web application structure
- CSS3 – Styling and user interface
- JavaScript – Application functionality
- TensorFlow.js – Machine learning model execution
- Google Teachable Machine – Model training and classification

### Libraries

- [TensorFlow.js](https://www.tensorflow.org/js)
- [Teachable Machine](https://teachablemachine.withgoogle.com/)

---

## 📁 Project Structure

```text
📦 MaskVision
 ┣ 📄 index.html
 ┗ 📄 README.md
```

---

## 🧠 How the Model Works

MaskVision AI uses a machine learning model trained using Google Teachable Machine.

The model classifies images into three categories:

1. 😷 **Mask On** – A person wearing a face mask.
2. 🙅 **No Mask** – A person not wearing a face mask.
3. 😐 **Improper Mask** – A person wearing a mask incorrectly.

### Working Process

1. Open the MaskVision AI application.
2. Click the **Start Scan** button.
3. Allow webcam permission.
4. The webcam captures the image.
5. The trained AI model processes the image.
6. The model predicts the mask category.
7. The prediction label and confidence probability are displayed.

---

## ⚙️ Model Configuration

This project uses a Google Teachable Machine image classification model.

Model URL:

```javascript
const URL = "https://teachablemachine.withgoogle.com/models/qfwIBmrBx/";
```

The model is loaded using:

```javascript
const modelURL = URL + "model.json";
const metadataURL = URL + "metadata.json";

model = await tmImage.load(modelURL, metadataURL);
```

You can replace this URL with your own Teachable Machine model URL.

---

## 🧪 How to Run Locally

### Step 1: Clone the Repository

```bash
git clone https://github.com/Aruthra07/MaskVision.git
```

### Step 2: Open the Project

Open the downloaded `MaskVision` folder in Visual Studio Code.

### Step 3: Run the Application

Open `index.html` using VS Code Live Server or another local web server.

### Step 4: Allow Camera Permission

Allow webcam access when prompted by the browser.

### Step 5: Start Detection

Click the **Start Scan** button to begin real-time face mask detection.

---

## 💻 System Requirements

- Modern web browser (Google Chrome, Microsoft Edge, Firefox, etc.)
- Webcam-enabled laptop or desktop
- Internet connection to load the AI model and libraries
- Webcam permission enabled
- Localhost or HTTPS for webcam access

---

## 🎯 Applications

- 🏫 Educational institutions
- 🏢 Offices and workplaces
- 🏥 Healthcare environments
- 🏬 Public places
- 🛡️ Safety awareness systems

---

## 🙋‍♀️ Author

**Aruthra**

AI & ML Project Developer

🔗 GitHub: https://github.com/Aruthra07

---


## 💙 MaskVision AI

**Detect. Identify. Protect.**

*"Technology meets safety—your face tells the story."*
