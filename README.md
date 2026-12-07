# 🎓 Smart Face Attendance System
**Semester Project: Digital Image Processing + Deep Learning**

## 📦 What to upload
Unzip this archive and upload **only** `Smart_Face_Attendance_DIP_DL.ipynb`. This README is for reference only.

- **Google Colab:** colab.research.google.com → File → Upload notebook
- **Kaggle:** kaggle.com/code → New Notebook → File → Import Notebook → turn **Internet ON** in Settings

## ▶️ How to run
1. Run every cell from **CELL 1** to **CELL 10** with **Shift + Enter**.
2. Copy your authtoken from https://dashboard.ngrok.com/get-started/your-authtoken
3. In **CELL 11**, set `NGROK_TOKEN = "your_token"` and run the cell.
4. Open the printed `https://...ngrok-free.app` link in **Google Chrome**, click **Visit Site**, and **Allow** camera access.

> 💾 Colab storage is wiped when the runtime stops. To keep registered students permanently, set `USE_GOOGLE_DRIVE = True` in CELL 2.

## 🔐 Teacher login
Only the teacher can open the **Registration** tab. Before running the notebook, set a private email and strong password in **CELL 2** (`TEACHER_EMAIL` and `TEACHER_PASSWORD`). No default credentials are included. The login is enforced on the server, so registration and removal requests are rejected without a valid login.

## ✅ Attendance tab (opens first)
1. Click **▶️ Start Attendance**.
2. A registered student simply looks at the camera. No questions are asked. A liveness check runs automatically for about 1 second.
3. If a real person is detected: **"✅ Muhammad Bilal — PRESENT · Attendance: 12/30 classes (40%)"**.
4. An unregistered face shows **"❌ Unknown Person"**.
5. A photo or video shown on a phone shows **"🚫 NOT A REAL PERSON IN FRONT OF THE CAMERA"** and attendance is **not** marked.
6. Each student can be marked present only once per day (a repeat visit shows "Already Present").
7. **✋ Manual Attendance (teacher only):** for students wearing a **mask or niqab**, or if the camera cannot recognise someone. Click **Open**, sign in, and tap **✅ Present** or **❌ Absent** next to the student. It works well on a phone: open the same link on the teacher's mobile. These records are labelled *(manual)*.
8. **⬇️ Download Excel Report**: P/A for every student and every day, with totals and percentages.

## 📝 Registration tab (teacher only)
1. Sign in with the teacher email and password.
2. Set **Total Classes** (e.g. 30) and click Save.
3. Enter the student's **name** and **roll number**, then click **📸 Start Registration**.
4. The camera prompts **"Please look straight at the camera"** and captures 5 samples automatically.
5. It then prompts **"Now turn your face to the LEFT"** and captures 3 samples.
6. The student appears in the list with a photo. Use **🗑️ Remove** to delete a student (their attendance records are deleted too).
7. **Clear Today's Attendance** resets the current day (useful for demos).

8. *(Optional)* **🛡️ Anti-Spoofing Calibration:** click *Capture real face*, then hold a phone showing a face photo and click *Capture phone screen*, then *Apply*. This tunes screen-texture detection for your camera.

Built-in checks: multiple faces, blurry image, poor lighting, face too far, **duplicate roll number**, and **the same face registered under a different name** (proxy prevention).

## 🛡️ How spoofing is prevented
Default **passive mode** (`LIVENESS_MODE = "passive"` in CELL 2): no instructions, about 1 second, 3 frames analysed.

| Check | Subject | What it does |
|---|---|---|
| **Anti-spoofing CNN** | DL | Two **MiniFASNet** networks classify the face as *real / printed photo / screen replay*. The average "real" probability must be ≥ `REAL_THRESHOLD` (0.60). |
| **Device-border detection** | DIP | Canny edges + contours + polygon approximation find a phone, tablet or photo frame around the face. |
| **Screen-texture detection** | DIP | A 2-D Fourier transform detects moiré patterns from screens. Enabled after calibration (Registration tab). |

If any check fails, the student is locked for 10 seconds (`SPOOF_LOCK_SECONDS`).

Optional **challenge mode** (`LIVENESS_MODE = "challenge"`): after the passive check, the student must also make **one random head turn** (LEFT or RIGHT). This also stops pre-recorded videos. If LEFT and RIGHT appear swapped on your camera, set `CHALLENGE_SIGN = -1`.

**Tuning:** if real students are wrongly rejected, lower `REAL_THRESHOLD` (e.g. 0.60 → 0.45). If phone photos get through, raise it (e.g. 0.75) or switch to challenge mode.

## 💡 Tips for best accuracy
- Light should fall on the face from the front (avoid a bright window behind the student).
- Register and take attendance under similar lighting.
- If a registered student is often shown as Unknown, lower `MATCH_THRESHOLD` in CELL 2 (0.40 → 0.36).
- If the wrong student is recognised, raise it (0.40 → 0.45).

## 📊 Results for the report
- **CELL 6:** DIP figures (landmarks, affine alignment, CLAHE, blur score, histogram)
- **CELL 7:** DL robustness test (similarity under brightness, blur, noise, rotation)
- **CELL 8:** anti-spoofing figures (CNN real score, phone-border detection, Canny edges, FFT spectra)
- **CELL 12** (after registering 2+ students): genuine vs impostor similarity histogram, PCA plot of embeddings, False Accept Rate / False Reject Rate, attendance table

## ❓ Possible viva questions
- **Where is DIP used?** CLAHE illumination correction, Laplacian-variance blur detection, brightness analysis, head-pose geometry from landmarks, affine face alignment, BGR → Lab/Gray conversion.
- **Where is DL used?** YuNet CNN for face detection and landmarks; SFace CNN for 128-D face embeddings.
- **Why is no retraining needed for a new student?** The model is trained with metric learning to produce embeddings. We only store embeddings and compare them with cosine similarity (few-shot learning).
- **What is cosine similarity?** The cosine of the angle between two vectors: 1 means identical direction, 0 means unrelated.
- **How are unknown people detected?** If the best similarity is below the threshold (0.40), the face is labelled Unknown.
- **Why capture a left-turned face?** To make recognition robust to pose variation.
- **How is proxy attendance prevented?** A face must match in 2 consecutive frames, and the same face cannot be registered under two names.
- **How does the system stop a phone photo or video?** A passive anti-spoofing CNN (MiniFASNet) checks whether the face is real, plus DIP checks for a device border (Canny + contours) and screen texture (FFT moiré). An optional random head-turn challenge adds protection against recorded videos.
- **What about students wearing a mask or niqab?** Face recognition needs the face to be visible, so the teacher marks them with the touch-based Manual Attendance panel (teacher login required, so students cannot mark themselves).
- **Limitations?** No anti-spoofing method is 100% secure. A high-quality screen held very close (so its border is not visible) may sometimes pass the passive check, and poor lighting can make the CNN reject a real person. Challenge mode, FFT calibration and threshold tuning reduce these risks. Future work: a CNN anti-spoofing model, depth/IR cameras, and storing a hashed password instead of plain text.

## License

This project is licensed under the [MIT License](LICENSE).
