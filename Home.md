Name: Veeral Shroff

Project Name: Latexify

Purpose and Goals of Latexify:
- Wanted to create a more accurate model that would scan handwritten math-related notes and create latex code for them. 
- Personally, I wanted to learn more about machine learning in general as my prior experience has not been anything related to this. 

Technical Description of Latexify: 
- The image is first loaded using opencv and converted to grayscale. Then it is converted into binary using thresholding to isolate background.
- Morphological operations then remove small noise and produce cleaner binary image. 
- Contours are extracted using cv2.findContours, which identifies connected components representing possible handwritten symbols.
- Bounding boxes are computed for each contour, and only those above certain width and height thresholds are kept as meaningful symbol candidates (for first version only area filter is used but width and height seemed to work better at filtering).
- Each cropped symbol image is passed to Tesseract OCR in single-character mode to obtain a predicted character.
- Mapping Function then converts the recognized characters into LaTeX equivalents based on pre-written list of possible symbols and combines them into a complete LaTeX expression.

Design Process:
- Originally was planning on using model I got from huggingface and try to train it with data to improve it, but realized this was not really possible and using the huggingface model would not need much of my own contribution. 
- After MVP date, given Prof. Hollerer's suggestion, I decided to use opencv instead. OpenCV allowed me to have more control over my own code and create a image recognition model of my own. I decided to focus purely on identifying individual symbols from each image and using Tesseract to actually identify the exact symbol. Tesseract has lots of data preloaded and so this is far more efficient than having to train a model of my own to recognize these symbols. This process allowed me to learn a good amount of the stuff involved in this project but also have a somewhat accurate project as well. 
- Most of my code is just regular python and built in features of opencv which can be found through simple google search. My symbol recognition runs due to Tesseract OCR, which I had to download for it to work on my computer. 
- While my project is not necessarily oriented towards users, I do recommend making sure opencv, numpy, tesseract ocr, and mathplotlib are all downloaded on your device before running my code. Additionally modify the image_path and tesseract locations in the top of the code to the exact location on your computer.  

Current best output:

<img width="708" height="647" alt="Screenshot 2025-12-10 at 6 36 44 PM" src="https://github.com/user-attachments/assets/68a18c4c-5dc1-4a7c-bf90-1a287bb50df2" />

Original Design:

<img width="525" height="593" alt="Screenshot 2025-12-10 at 6 58 12 PM" src="https://github.com/user-attachments/assets/5ccd8382-b820-4993-95e0-4a09b272ec27" />


