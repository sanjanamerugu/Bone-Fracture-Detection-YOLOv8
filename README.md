# 🦴 Bone Fracture Detection & Diagnosis

A deep learning project that detects bone fractures from X-ray images using a **custom-trained YOLOv8 model** and provides detailed **AI-generated medical analysis** via **Google Gemini 1.5 Pro**.

---

## 🚀 Features
- Upload X-ray images via **Streamlit** interface
- Real-time fracture detection with YOLOv8 (`bonefracture.pt`)
- Automatic annotated image output
- AI-powered medical explanation using Gemini API
- FastAPI backend for handling model predictions

---

## 🛠️ Tech Stack
| Component         | Technology Used |
|-------------------|-----------------|
| Model             | YOLOv8 (Ultralytics) |
| AI Explanation    | Google Gemini 1.5 Pro |
| Frontend          | Streamlit |
| Backend API       | FastAPI |
| Language          | Python |
| Others            | OpenCV, Pillow, python-dotenv |

---

## 📂 Project Structure

Bone_fracture_detection/
│── app.py            # Streamlit frontend  
│── server.py         # FastAPI backend  
│── predicted.py      # YOLO prediction helper  
│── temp.py/temp2.py  # Testing scripts  
│── test_gemini.py    # Gemini API test  
│── bonefracture.pt   # Trained YOLO model  
│── styles.css        # Frontend styles  
│── requirements.txt  # Dependencies  
│── .env.example      # Env file template  
│── README.md         # Project documentation  

---

## 🚀 How to Run the Project

### 1️⃣ Clone the repository
```bash
git clone https://github.com/ManognaKoppera/Bone_Fracture_Detection.git
cd Bone_Fracture_Detection
```

### 2️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Set up environment variables
- Create a `.env` file in the root directory  
- Copy contents from `.env.example` and replace with your API key  

Example:
```
GEMINI_API_KEY=your_api_key_here
```

### 4️⃣ Run the application

**Option 1 – Streamlit**
```bash
streamlit run app.py
```

**Option 2 – FastAPI + Uvicorn**
```bash
uvicorn server:app --reload
```

### 5️⃣ Test with sample X-ray images
- Use the included `bf1.jpg` to `bf7.jpg` files  
- Upload them to the interface to see detection and AI explanation  

---

## 📊 Project Workflow
![Workflow Diagram](workflow.png)

---

## 📷 Screenshots

![App Screenshot 1](screenshot1.png)
![App Screenshot 2](screenshot2.png)
![App Screenshot 3](screenshot3.png)
![App Screenshot 3](Screenshot4.png)



---

## ⚙️ How It Works
1. User uploads an X-ray image  
2. YOLOv8 model detects fracture location  
3. Annotated image is displayed  
4. Google Gemini generates medical explanation  

---

## 📜 License
This project is licensed under the MIT License.

---
