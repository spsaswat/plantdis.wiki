
## **1. Welcome to PlantDis!**

Welcome! PlantDis is an intelligent plant disease diagnostic tool designed for farmers, gardening enthusiasts, and agricultural researchers. By using machine-learning models, our application helps you identify diseases on plant leaves and provides relevant advice to help you better manage plant health.

> PlantDis is a research and teaching project. Its results are not a substitute for diagnosis by a plant pathologist or agronomist. Do not use them alone to decide on treatment, chemical application, quarantine, or biosecurity actions.

**Core Features:**
* Analyze plant diseases by taking a photo or uploading one from your gallery.
* Receive diagnostic results powered by machine-learning models.
* **(New in 2026)** Analyze a drone image that covers many leaves. Find the leaves by drawing them, importing SAM masks, or letting the built-in leaf model detect them; check the masks, and PlantDis diagnoses every leaf as one batch.
* **(New in 2026)** Use the app without an account in local guest mode; data stays on your device.
* Get personalized advice by chatting with AI models like Gemini (an API key must be configured).
<p align="center">
<img width="200" alt="Screenshot_20251020_151627" src="https://github.com/user-attachments/assets/5c8041e6-3534-4c0b-abaa-3cfa4b341180" />
</p>

## **2. Getting Started**

### **2.1 Sign in, or continue as a guest**

On the welcome screen you can:
* **Login / Register** with a PlantDis account (cloud mode). Your images and results are stored in Firebase so you can reach them later and from other devices.
* **Continue as Guest** without creating an account.

**Local guest mode.** In local guest mode your images and analysis results are saved only on the device you are using. Nothing is uploaded, and the data is not available on other devices.
* On platforms that support cloud storage (such as Windows and macOS), a switch labelled **Save data on cloud** appears under the buttons. Turn it **off** before choosing **Continue as Guest** to keep everything local. With it **on**, the guest session uses Firebase.
* On Linux the cloud switch is not shown and guest mode is always local.
* Optional AI suggestions and chat still need an internet connection and an API key.

### **2.2 Home Screen Overview**

After opening the app, you will see the home screen:
* **Diagnostic functions:** floating buttons at the bottom right of the home page. **Upload from Gallery** lets you choose a leaf photo. The second button is **Take Picture** on phones and tablets, and **Select drone image** on desktop (Windows, macOS, Linux), where it starts the drone workflow described in section 4.
* **History:** the home page displays your previous diagnoses (**Result**) and tasks currently being processed (**Processing**). A drone image that was processed as a batch appears as one card, labelled **Drone Image · N leaves**, instead of N separate entries.
* **AI Chat:** the **[Chat]** icon at the bottom center of the screen allows you to talk with an AI assistant.
* **Settings:** tap the icon in the top-left corner to enter the settings page.
<p align="center">
<img width="200" alt="Screenshot_20251020_151654" src="https://github.com/user-attachments/assets/0517c5af-eb38-4d2d-aab0-bd2e26600dd6" />
</p>


## **3. How to Diagnose a Single Leaf (Core Steps)**

### **Step 1: Select a Leaf Image**
You can submit an image in one of two ways:
* **Take Picture:** launches your camera to take a picture of the affected leaf (phones and tablets).
* **Upload from Gallery:** select a previously captured photo from your device.

> **Photo Tips:**
> * Try to shoot in natural light, avoiding harsh glare or shadows.
> * Ensure the disease symptoms on the leaf are in focus and clearly visible.
> * Keep the background simple to minimize distractions.
> * Make one leaf the main subject of the picture. For many leaves at once, use the drone workflow in section 4.

Supported file types for cloud storage are JPEG and PNG. Images chosen from the gallery are reduced to at most 1024 × 1024 pixels before analysis.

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
    * **Confidence:** the model's confidence score for the result.
    * **Detection Time:** the time taken for the analysis.
* **AI Suggestion:** provides initial treatment advice for the identified disease (needs an API key; see the FAQ).
* **Notes:** you can add your own personal notes to this diagnosis.
<p align="center">
<img width="200" alt="wechat_2025-10-20_152655_459" src="https://github.com/user-attachments/assets/20742a3d-d98e-4ade-b4d5-36afac7aafbf" />
</p>

> Dedicated disease models are bundled for apple, corn, grape, pepper, potato and tomato. For other recognised plants PlantDis uses a general model, so results for those plants are less specific.


## **4. Analyzing a Drone Image (Batch Mode, Desktop)**

Use this when one photo covers many leaves, for example a drone image of a crop row. PlantDis gives every leaf its own mask, you check the masks, and PlantDis diagnoses each leaf and then shows a combined summary. Nothing is analysed until you have reviewed the masks.

### **4.1 Before you start**
* The drone workflow is available on desktop (Windows, macOS, Linux) through the **Select drone image** button.
* PlantDis only accepts images that look like drone captures. It checks the file name and the EXIF information for known drone brands (for example DJI, Mavic, Phantom, Inspire, Matrice, Autel, Parrot, Skydio). If the check fails, a notice asks you to "select an image captured by a drone camera". If you are sure the picture is from a drone, make sure the original file and its metadata have not been stripped or renamed by another program.
* Choose a sharp image where each leaf you care about is visible. Every leaf region must be at least **16 × 16 pixels** in the original image; smaller regions are skipped and shown as failed.

### **4.2 Choose a segmentation mode**
After you select the image, the **Choose segmentation mode** screen shows a preview and three options:

| Option | When to use it |
|:--|:--|
| **Manual segmentation** | You trace each leaf yourself with the pen. Works with any drone image and needs no extra files. Best for a few leaves. |
| **Automatic segmentation** | The built-in leaf model finds every leaf for you, then you review the masks. Best for images with many leaves. |
| **Import SAM masks (.npy)** | You already have masks made for this exact image by the Segment Anything Model (SAM), saved as a NumPy `.npy` file. PlantDis loads them and you review them. |

SAM does not run inside PlantDis. The `.npy` file must be generated beforehand, from the same image you selected here.
<p align="center">
<img width="600" alt="Choose segmentation mode screen" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-segmentation-mode.jpg" />
</p>

### **4.3 Automatic segmentation**
The leaf model (Mask R-CNN) runs on your computer. It cuts the image into overlapping tiles and detects the leaves in each one, so the image is not uploaded while it searches.
1. A progress screen shows your drone image with a card at the bottom: first **Loading the leaf model…**, then **Finding leaves… N%** with a progress bar.
2. A large image can take a few minutes. Choose **Cancel** to stop; nothing is saved.
3. When the search ends, PlantDis saves the image (**Uploading image…**, which cannot be cancelled) and opens the mask editor with one mask per leaf found.
4. If no leaves are found, PlantDis says so. Try **Manual segmentation** instead.

The detected masks are a starting point. Always check them in the editor before processing.
<p align="center">
<img width="600" alt="Automatic segmentation progress" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-auto-segmentation-progress.jpg" />
</p>

### **4.4 The mask editor**
All three modes open the same mask editor. A **mask** is the outline of one leaf. Each leaf needs its own mask. The editor is titled **Draw leaf masks** in manual mode and **Review segmentation masks** in automatic and import modes.

| Control | What it does |
|:--|:--|
| **Pen** | Draw to add area to the selected mask. |
| **Erase** | Draw to remove area from the selected mask. |
| **Add mask** | Start a new, empty mask for the next leaf. |
| **Delete selected** | Remove the selected mask (you are asked to confirm). |
| **Undo** (top right) | Reverse your last change. |
| **Process** | Analyse all masks. Available once at least one mask contains area. |

Other tips:
* Click a coloured mask on the image to select it.
* Right-drag to move the image and use the mouse wheel to zoom.
* You only need to trace the edge of each leaf; the area is filled in for you.
* The mask counter above the buttons shows how many masks you have.
* Tap the help icon (question mark) in the editor for illustrated step-by-step guides: **How to draw masks** in manual mode, **How to review masks** in automatic and import modes.

**Manual mode:** a blank mask is already selected. With **Pen**, trace the first leaf, choose **Add mask**, trace the next, and repeat. Use **Erase** to fix mistakes.
<p align="center">
<img width="600" alt="Drawing a leaf mask in manual mode" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-manual-masks.jpg" />
</p>

**Automatic and import modes:** PlantDis shows the masks found by the leaf model or loaded from the `.npy` file. Zoom in and check each one. Use **Pen** and **Erase** to correct a mask, **Add mask** for a leaf that was missed, and **Delete selected** for extra or wrong masks. Empty masks in a `.npy` file are ignored, and the editor tells you how many.
<p align="center">
<img width="600" alt="Reviewing 384 masks found by automatic segmentation" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-review-masks.jpg" />
</p>

### **4.5 Requirements for the `.npy` mask file (import mode)**
* NumPy format version 1, 2 or 3, saved in C order (not Fortran order).
* Values of type `bool` or `uint8`.
* Shape `(N, 1, H, W)`, `(N, H, W)` or `(H, W)`, where H × W matches the **oriented** size of the image you selected (width and height as displayed, after any EXIF rotation).
* Do not resize, crop or rotate the image or the mask file separately. If you do, the sizes will no longer match and PlantDis will reject the file with an error message. Empty masks are ignored.

### **4.6 Processing and results**
1. Choose **Process**. PlantDis analyses each leaf through the same pipeline as a single leaf and shows progress as completed / total, leaf by leaf.
2. To end early, choose **Stop processing** and confirm. The current leaf finishes, leaves already analysed are kept, and the rest are left unprocessed.
3. When the batch finishes, the **Drone Image Result** page opens. It shows:
   * The drone image with a box around each leaf. Tap a box to open that leaf's own result page.
   * **Summary:** leaves, healthy, diseased and failed counts, status, the most common disease, average confidence and species.
   * **Breakdown:** disease counts.
   * **AI Suggestion** for the batch, when an API key is configured.
   * **Leaves (N):** each leaf with its diagnosis, confidence and status; tap a leaf to open its result page.
4. The status is **Completed**, **Completed with errors** (some leaves failed, for example because they were too small), **Stopped early** or **Failed**.
5. The batch is saved as one card (**Drone Image · N leaves**, with diseased, healthy and failed counts) on the home page and the results list. In cloud mode it is stored in Firebase; in local guest mode it is stored on the device.
6. To remove it, use the delete (trash) icon on the card, or **Delete Result** on the Drone Image Result page. This deletes the drone image result **and all of its leaf results**.
<p align="center">
<img width="600" alt="Batch processing progress" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-batch-processing.jpg" />
<img width="600" alt="Drone Image Result page" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-result.jpg" />
<img width="600" alt="Drone image card on the home page" src="https://raw.githubusercontent.com/wiki/spsaswat/plantdis/images/user-manual/drone-home-card.jpg" />
</p>

> Some predictions from the existing models are still wrong on drone images, for example the species on pepper drone images. Check results that matter before acting on them.


## **5. Advanced Features**

### **Chat with AI**
If you need more detailed advice, tap the **[Chat]** icon on the home screen. Here, you can:
* Choose a model: **Gemini Flash** or **Gemini Flash Lite** (Gemini key), or **Llama 4 Scout** or **Qwen3 30B** (OpenRouter key).
* Ask questions related to plant care or disease management to get personalized answers.
* Turn on the **ChatGuard** filter to keep answers about plants and plant disease, and clear the chat history when you want a fresh start.

AI suggestions and chat need a Gemini or OpenRouter API key to be configured for the build you are using (see [Optional AI suggestions](https://github.com/spsaswat/plantdis/blob/main/README.md#optional-ai-suggestions) in the project README). Disease detection itself does not need a key. AI-generated advice can be incomplete or wrong; verify it with a qualified source.
<p align="center">
<img width="200" alt="Screenshot_20251020_153144" src="https://github.com/user-attachments/assets/2c1d0294-cb43-4ef4-96c5-afd857712118" />
</p>

### **Personalized Settings**
On the settings page, you can:
* Switch between the app's Day/Night modes.
* **Segmentation Confidence Threshold** (60%, 70%, 80%, 85%, 90% or 95%; default 80%): a lower threshold captures everything that might be a leaf (useful in tricky lighting), while a higher threshold keeps only the most definite leaf areas for a cleaner diagnosis.
* **Default Segmentation Model** (ONNX or TFLite; default ONNX): the model used to segment the leaf in single-leaf analysis. If one model gives poor results on your images, try the other.
<p align="center">
<img width="200" alt="Screenshot_20251020_153240" src="https://github.com/user-attachments/assets/b7e2f5c5-fcae-4ac4-b41a-df6366ddd797" />
<img width="200" alt="Screenshot_20251020_153306" src="https://github.com/user-attachments/assets/c4acb084-000a-413c-8dda-59c65d42149a" />
<img width="200" alt="Screenshot_20251020_153314" src="https://github.com/user-attachments/assets/4247b435-5e2f-4ddf-aaf1-198a29c8a1c6" />
</p>

### **Handling Special Cases**
* **"No Plant Leaves Detected":** the image quality is poor or the subject is unclear. Go back and retake a clearer photo with the leaf as the main subject.
* **"Please select an image captured by a drone camera" (drone workflow):** the file name or EXIF data does not look like a drone capture. See section 4.1.
* **"No leaves were found in this image" (automatic mode):** the leaf model found nothing it was confident about. Use manual segmentation instead.
* **"The leaf segmentation model is missing" (automatic mode):** this copy of PlantDis was built without the leaf model file (`assets/models/desktop/leaf_mask_rcnn_v3.onnx`). Use manual segmentation or SAM import, or ask the team for a build that includes the model.
* **Mask file rejected (import mode):** the `.npy` file is not in the required format or its size does not match the image. See section 4.5.
* **A leaf shows as failed in a batch:** its region was smaller than 16 × 16 pixels or could not be analysed. Go back, enlarge the mask or add it again, and reprocess.

---

## **6. Frequently Asked Questions (FAQ)**

**Q: How should I take photos for the best disease detection results?**
A: Take clear, well-lit photos of affected leaves with the symptoms visible. Avoid blurry images, extreme close-ups, or photos with heavy shadows. Natural daylight works best; try to fill the frame with one leaf. For several leaves in one picture, use the drone workflow.

**Q: Which plants and diseases does PlantDis detect?**
A: PlantDis recognises 14 plants: apple, blueberry, cherry, corn, grape, orange, peach, pepper, potato, raspberry, soybean, squash, strawberry and tomato. Dedicated disease models are included for apple, corn, grape, pepper, potato and tomato; other recognised plants use a general model, so a recognised plant does not guarantee a plant-specific disease result.

**Q: Do I need an account to use the app?**
A: No. You can **Continue as Guest**. In local guest mode your data stays on the device. Creating an account (cloud mode) lets you keep your history in the cloud and reach it from other devices.

**Q: How accurate is the disease detection?**
A: Accuracy depends on the plant, the image quality and the lighting, and it has not been formally validated for every plant or device. Confidence scores show how sure the model is; they are not a guarantee of a real-world diagnosis. Use PlantDis as a screening aid, not a final answer.

**Q: Can I use PlantDis on multiple devices?**
A: PlantDis projects exist for Android, iOS, Windows, macOS, Linux and Web. The drone workflow is available on desktop. Your history syncs between devices only in cloud mode (signed-in account); local guest data stays on one device.

**Q: Why does the drone workflow reject my image?**
A: PlantDis checks the file name and EXIF information for a known drone brand. Images that have lost their metadata or come from an unlisted drone can be rejected. See section 4.1.

**Q: Do I need a SAM `.npy` file to segment a drone image?**
A: No. **Automatic segmentation** finds the leaves with the built-in model, and **Manual segmentation** lets you draw them. A `.npy` file is only needed for **Import SAM masks**, because SAM runs outside the app; generate the masks from the exact image you plan to select in PlantDis.

**Q: Is my drone image uploaded during automatic segmentation?**
A: No. The leaf model runs on your computer. After it finishes, the image is saved like any other: to Firebase in cloud mode, or only on the device in local guest mode.

---

## **7. Contact Us**

If you encounter any issues or have valuable suggestions, please visit our project website:
* **Project Website:** [https://plantdis.github.io/]
* **Source code and issues:** [https://github.com/spsaswat/plantdis](https://github.com/spsaswat/plantdis)
* **2026 pitch video (2–3 min demo):** [https://youtu.be/DSwiBgOhnF4](https://youtu.be/DSwiBgOhnF4)

Thank you for using PlantDis!
