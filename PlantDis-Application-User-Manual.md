# **PlantDis Application User Manual**

## **1. Welcome to PlantDis!**

Welcome! PlantDis is an intelligent plant disease diagnostic tool designed for farmers, gardening enthusiasts, and agricultural researchers. By using advanced artificial intelligence, our application helps you quickly and accurately identify diseases on plant leaves and provides relevant advice to help you better manage plant health.

**Core Features:**
* Quickly analyze plant diseases by taking photos with your phone or uploading them from your gallery.
* Receive high-precision diagnostic results powered by machine learning models.
* Get professional, personalized advice by chatting with advanced AI models like Gemini.
<p align="center">
<img width="200" alt="Screenshot_20251020_151627" src="https://github.com/user-attachments/assets/5c8041e6-3534-4c0b-abaa-3cfa4b341180" />
</p>

## **2. Home Screen Overview**

After opening the app, you will see a user-friendly home screen:
* **Diagnostic Functions:** The **[Take Photo]** and **[Choose from Album]** buttons in the center of the screen are your main starting points.
* **History:** The home page displays your previous diagnostic history (**Result**) and any tasks currently being processed (**Processing**).
* **AI Chat:** The **[Chat]** icon at the bottom center of the screen allows you to talk with an AI expert at any time.
* **Settings:** Tap the icon in the top-left corner to enter the settings page for personalization.
<p align="center">
<img width="200" alt="Screenshot_20251020_151654" src="https://github.com/user-attachments/assets/0517c5af-eb38-4d2d-aab0-bd2e26600dd6" />
</p>


## **3. How to Diagnose a Plant Disease (Core Steps)**

### **Step 1: Select a Leaf Image**
You can submit an image in one of two ways:
* **[Take Photo]:** Launches your camera to take a picture of the affected leaf.
* **[Choose from Album]:** Select a previously captured photo from your phone's gallery.

> **Photo Tips:**
> * Try to shoot in natural light, avoiding harsh glare or shadows.
> * Ensure the disease symptoms on the leaf are in focus and clearly visible.
> * Keep the background simple to minimize distractions.

### **Step 2: Confirm the Detection Area**
After submitting the photo, the app will perform a preliminary analysis:
1.  The screen will display **"Plant Leaves Detected"** with technical information like the Method (e.g., TFLite Model) and Leaf Probability.
2.  Next, you will see the **Segmentation Result** and be asked, **"Is the detected plant correct?"** The app will also show the identified plant type, for example: `Plant: grape (100.0%)`.
3.  You can tap **[Yes, continue]** to confirm or **[No, I'll choose]** to make a manual correction.
<p align="center">
<img width="200" alt="wechat_2025-10-20_152624_896" src="https://github.com/user-attachments/assets/96fd49ff-74d9-453f-b08a-77fd41457a3d" />
</p>

### **Step 3: View the Analysis Results**
After confirmation, you will see the final diagnostic report, which includes:
* **Analysis Results:**
    * **Detected Disease:** e.g., Grape Leaf blight.
    * **Confidence:** The AI's confidence score for the result.
    * **Detection Time:** The time taken for the analysis.
* **AI Suggestion:** Provides initial treatment advice for the identified disease.
* **Notes:** You can add your own personal notes to this diagnosis.
<p align="center">
<img width="200" alt="wechat_2025-10-20_152655_459" src="https://github.com/user-attachments/assets/20742a3d-d98e-4ade-b4d5-36afac7aafbf" />
</p>


## **4. Advanced Features**

### **Chat with AI**
If you need more detailed professional advice, tap the **[Chat]** icon on the home screen. Here, you can:
* Choose from different AI models (including **Gemini**) to interact with.
* Ask any questions related to plant care or disease management to get personalized answers.
* Use filters to ensure you only receive responses related to plant diseases for more targeted assistance.
<p align="center">
<img width="200" alt="Screenshot_20251020_153144" src="https://github.com/user-attachments/assets/2c1d0294-cb43-4ef4-96c5-afd857712118" />
</p>

### **Personalized Settings**
On the settings page, you can:
* Switch between the app's Day/Night modes.
* **Fine-tune the confidence threshold:** This advanced feature gives you granular control over the AI's detection sensitivity. A lower threshold will capture everything that might be a leaf (useful in tricky lighting), while a higher threshold will only select the most definite leaf areas for a cleaner, more precise diagnosis.
<p align="center">
<img width="200" alt="Screenshot_20251020_153240" src="https://github.com/user-attachments/assets/b7e2f5c5-fcae-4ac4-b41a-df6366ddd797" />
<img width="200" alt="Screenshot_20251020_153306" src="https://github.com/user-attachments/assets/c4acb084-000a-413c-8dda-59c65d42149a" />
<img width="200" alt="Screenshot_20251020_153314" src="https://github.com/user-attachments/assets/4247b435-5e2f-4ddf-aaf1-198a29c8a1c6" />
</p>

### **Handling Special Cases**
If the app displays a **"Leaf Not Detected"** message, it usually means the image quality is poor or the subject is unclear. Please go back and retake a clearer photo with the leaf as the main subject.

---

## **5. Frequently Asked Questions (FAQ)**

**Q: How should I take photos for the best disease detection results?**
A: For optimal results, take clear, well-lit photos of affected leaves showing symptoms clearly. Avoid blurry images, extreme close-ups, or photos with heavy shadows. Natural daylight works best, and try to fill the frame with the leaf while showing the disease symptoms. The app works with both individual leaves and plant sections.

**Q: What makes PlantDis different from other plant disease apps?**
A: PlantDis is specifically trained on Australian agricultural data and uses cutting-edge MobileNetV2 and Mask R-CNN models with visible, UV, and hyperspectral imaging data. Unlike generic plant apps, we focus exclusively on crop diseases with >95% accuracy and provide localized treatment recommendations based on Australian farming conditions and protocols.

**Q: Which crops and diseases does PlantDis detect?**
A: PlantDis can identify 39 different plant conditions across 14 high-value crops including wheat, corn, potato, tomato, apple, grape, and more. The system covers common diseases like blight, rust, powdery mildew, and various fungal infections.

**Q: Do I need an account to use the app?**
A: No account is required for basic disease detection features. However, creating an optional account allows you to save your diagnosis history, access advanced analytics, and sync data across multiple devices.

**Q: How accurate is the disease detection?**
A: Our AI models achieve over 95% accuracy in disease detection. The system uses advanced machine learning (MobileNetV2) and computer vision (Mask R-CNN) trained on extensive datasets including visible, UV, and hyperspectral imaging data.

**Q. Can I use PlantDis on multiple devices?**
A: Yes! PlantDis is available on both mobile (iOS and Android) and desktop platforms. You can install it on multiple devices and optionally sync your data across them with an account.

---

## **6. Contact Us**

If you encounter any issues or have valuable suggestions, please visit our project website:
* **Project Website:** [https://plantdis.github.io/]

Thank you for using PlantDis!