# **Nano Banana + Veo3 – AI Image-to-Video Automation Workflow (n8n)**

## **1. Overview**
<img width="964" height="190" alt="AI Image to viideo generator" src="https://github.com/user-attachments/assets/3da473be-375a-4c20-8753-48bc694cb804" />



The **Nano Banana + Veo3** workflow is an advanced **Telegram-driven AI media pipeline** built in **n8n**.
It enables users to:

1. Send an **image + caption prompt** via Telegram.
2. Generate a **new AI-edited image** using **Google Gemini (Nano Banana)**.
3. Review the generated image and choose to:

   * Re-edit the image, or
   * Convert the image into a **short cinematic AI video** using **Veo3_fast via KIE.AI**.
4. Receive the final **image or video directly in Telegram**.

The workflow implements a **human-in-the-loop feedback cycle**, combining:

* Image generation
* User approval
* Intent classification
* Conditional branching
* Image-to-video generation

---

## **2. High-Level Architecture**

**Input Channel**

* Telegram Bot (image + caption)

**AI Services**

* Google Gemini (Nano Banana) – Image generation
* OpenAI GPT-4o – Intent classification & prompt engineering
* KIE.AI Veo3_fast – Image-to-video generation

**Storage / Utilities**

* ImgBB – Temporary image hosting
* Base64 ↔ Binary conversions

**Output Channel**

* Telegram (image preview, approval UI, final video)

---

## **3. Workflow Entry Point**

### **3.1 Telegram Trigger**

**Node:** `Telegram Trigger`

* Listens for incoming Telegram messages
* Expects:

  * An **image**
  * A **caption** (used as the initial prompt)

This node captures:

* `message.photo[].file_id`
* `message.caption`
* `message.chat.id`

---

## **4. Image Retrieval from Telegram**

### **4.1 Get File Path**

**Node:** `Get File Path` (HTTP Request)

* Calls Telegram API:

  ```
  GET /getFile?file_id=<photo_id>
  ```
* Returns the `file_path` for the uploaded image.

---

### **4.2 Edit Fields – Build Image URL**

**Node:** `Edit Fields`

Creates:

* `img_url` → Public Telegram file URL
* `prompt` → Telegram caption text

This prepares the image for downstream AI processing.

---

### **4.3 Download Image**

**Node:** `HTTP Request1`

* Downloads the image binary using `img_url`.

---

### **4.4 Extract Binary to Base64**

**Node:** `Extract from File`

* Converts the downloaded image into a Base64 string (`outputData`)
* Required format for Gemini image input.

---

## **5. AI Image Generation (Nano Banana)**

### **5.1 Google Nano Banana API Call**

**Node:** `Google Nano Banana API Call`

* Calls **Gemini 2.5 Flash Image Preview**
* Inputs:

  * Base64 image
  * User caption prompt
* Output:

  * AI-generated image (Base64)

This step performs **image editing / transformation** based on the prompt.

---

### **5.2 Extract Generated Image**

**Node:** `Code`

* Navigates the Gemini response structure
* Extracts the final Base64 image data:

  ```
  candidates[0].content.parts[-1].inlineData.data
  ```

---

### **5.3 Convert AI Image to Binary**

**Nodes:**

* `Edit Fields1`

* `Convert to File`

* Stores image as:

  * `GoogleCreatedImage` (binary)

---

### **5.4 Send Image to Telegram**

**Node:** `Send Image`

* Sends the AI-generated image back to the user
* Acts as a **preview step**

---

## **6. User Approval & Feedback Loop**

### **6.1 Send Approval Message**

**Node:** `Send message and wait for response`

* Displays the generated image
* Shows a **custom Telegram form** with two options:

  1. **Approved! Process the video**
  2. **Undo this edit and try again**

This creates a **decision checkpoint**.

---

## **7. Intent Detection (AI-Based Routing)**

### **7.1 Approval Processing**

**Node:** `Approval Processing` (LangChain)

* Uses **GPT-4o**
* Analyzes the Telegram form response
* Outputs structured JSON:

```json
{
  "intent": "VIDEO | RE-CREATE",
  "prompt": "user prompt"
}
```

---

### **7.2 Switch Node**

**Node:** `Switch`

Routes execution based on intent:

| Intent      | Path                      |
| ----------- | ------------------------- |
| `RE-CREATE` | Image re-edit loop        |
| `VIDEO`     | Video generation pipeline |

---

## **8. Re-Edit Flow (RE-CREATE)**

### **8.1 User Notification**

**Node:** `Send a text message`

* Confirms re-edit request
* Displays updated prompt
* Loops back to **Nano Banana image generation**

This enables **iterative image refinement**.

---

## **9. Video Generation Flow (VIDEO)**

### **9.1 Prepare Final Image**

**Nodes:**

* `Edit Fields4`

* `Convert to File1`

* Uses the approved image as the **video reference frame**.

---

### **9.2 Upload Image to ImgBB**

**Node:** `Upload Img to ImgBB`

* Converts binary image → public URL
* Required for Veo3 image-to-video input.

---

### **9.3 Cinematic Scene Description**

**Node:** `Analyze Image` (OpenAI Vision)

* Combines:

  * Image content
  * User prompt
* Produces a **cinematic paragraph** describing:

  * Scene
  * Camera
  * Lighting
  * Mood
  * Motion

---

### **9.4 Veo3 Prompt Engineering Agent**

**Node:** `AI Agent`

* Converts cinematic description into **UGC-style Veo3_fast prompts**
* Enforces:

  * 8-second scenes
  * Casual dialogue (≤150 chars)
  * Handheld / phone-style video

Outputs structured JSON:

```json
{
  "prompt": "final veo3 video prompt"
}
```

---

### **9.5 Build Veo3 API Payload**

**Node:** `Code1`

Constructs request:

```json
{
  "model": "veo3_fast",
  "aspectRatio": "9:16",
  "prompt": "...",
  "imageUrls": ["imgbb_url"]
}
```

---

### **9.6 Send Video Generation Request**

**Node:** `HTTP Request`

* Sends payload to **KIE.AI Veo API**
* Receives `taskId`

---

### **9.7 Poll for Completion**

**Nodes:**

* `Wait`

* `Obtain the generated status`

* `IF`

* Polls every few seconds

* Checks:

  * `successFlag == 1`

---

### **9.8 Deliver Video to Telegram**

**Node:** `Send a video`

* Sends final Veo3-generated video URL
* Ends workflow successfully

---

## **10. Key Features**

* Human-in-the-loop AI workflow
* Multi-model orchestration (Gemini + OpenAI + Veo3)
* Telegram-native UX
* Iterative image editing
* Automatic cinematic video generation
* Fully serverless (API-driven)

---

## **11. Use Cases**

* AI content creation bots
* Telegram-based creative tools
* Social media video generation
* UGC ad production
* Rapid prototyping of AI pipelines

---

## **12. Security Notes**

* API keys must be stored securely
* Avoid hardcoding secrets in shared workflows
* Rate-limit external API calls where possible

---

If you want, I can next:

* Convert this into **GitHub Markdown**
* Create a **diagram (architecture flow)**
* Simplify it into **user-facing documentation**
* Or help you **modularize this workflow** for reuse
