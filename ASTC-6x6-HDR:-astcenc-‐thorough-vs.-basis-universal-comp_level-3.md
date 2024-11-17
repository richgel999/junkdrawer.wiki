The LDR sRGB image was converted to linear light RGB, scaled to 100 nits (typical SDR monitor brightness is 80-100 nits), saved as .EXR and then compressed with the two compressors (latest ARM astcenc command line vs. basisu ASTC HDR 6x6). The compressor's ASTC output was then unpacked to half float and then converted back to SDR sRGB (by dividing by 100 nits and applying the linear to sRGB transfer function) and saved to .PNG for easy viewing on the web.

ARM astcenc:  
![image](https://github.com/user-attachments/assets/5575a76c-6a30-4c46-b2d0-5de584993b3a)

basisu:  
![image](https://github.com/user-attachments/assets/bb098146-31db-4537-a470-81445998c7fc)

original image:  
![image](https://github.com/user-attachments/assets/f10d2dce-87e4-4ede-9eb1-b8c6cc734a05)

---

ARM astcenc exhaustive:  
![image](https://github.com/user-attachments/assets/1fa7438f-50fb-4384-a65f-d082adc7e281)

basisu:  
![image](https://github.com/user-attachments/assets/e90698fe-e621-42ec-adba-2caacaf00dfb)

original image:  
![image](https://github.com/user-attachments/assets/42814a74-b0a2-4d07-aced-0ac20ab3869b)

---
ARM astcenc exhausive:  
![image](https://github.com/user-attachments/assets/67d7b599-81a0-46af-a282-46d4c578591f)

basisu:  
![image](https://github.com/user-attachments/assets/558f17e7-1fb1-43e4-9a4f-0f365cc980ee)

original image:  
![image](https://github.com/user-attachments/assets/0601c6a6-9029-489c-893e-1f12d00dc5bc)

