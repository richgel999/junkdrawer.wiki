# ASTC 6x6 HDR: astcenc vs. basis universal

ASTC 6x6 HDR: astcenc -ch ‐thorough or ‐exhaustive vs. basis universal comp_level 3

Each LDR sRGB test image was converted to linear light RGB (a standard sRGB->linear conversion), scaled to a luminance of 100 [nits](https://en.wikipedia.org/wiki/Candela_per_square_metre) (typical SDR monitor brightness is 80-100 nits), saved as a standard .EXR file and then compressed with the two compressors (latest ARM astcenc command line vs. basisu ASTC HDR 6x6). Each compressor's standard ASTC HDR format output was then unpacked to half float and then converted back to SDR sRGB (by dividing by 100 nits and applying the linear to sRGB transfer function), then saved to .PNG for easy viewing on the web.

I've uploaded the first two test .EXR files (the lake image and the yellow flower image) into this repo [here](https://github.com/richgel999/junkdrawer). (See `upconverted_base.exr` and `upconverted_texture16.exr`.) You can download these images and view them using the online [OpenHDR viewer](https://viewer.openhdr.org/), and compress/decompress them using astcenc yourself for verification. Example command lines:

```
astcenc-avx2.exe -ch upconverted_base.exr base.astc 6x6 -exhaustive
astcenc-avx2.exe -dh base.astc base.exr
```

Note these images are not outliers: it's easy to find many others that get compressed very badly with astcenc in HDR mode. The problem isn't the ASTC HDR format, which is excellent. **There is a problem in ARM's reference encoder.**

---

ARM astcenc exhaustive:  
![image](https://github.com/user-attachments/assets/1fa7438f-50fb-4384-a65f-d082adc7e281)

basisu:  
![image](https://github.com/user-attachments/assets/e90698fe-e621-42ec-adba-2caacaf00dfb)

original image:  
![image](https://github.com/user-attachments/assets/42814a74-b0a2-4d07-aced-0ac20ab3869b)

---
ARM astcenc exhaustive:  
![image](https://github.com/user-attachments/assets/67d7b599-81a0-46af-a282-46d4c578591f)

basisu comp_level=0 (fastest):  
![image](https://github.com/user-attachments/assets/558f17e7-1fb1-43e4-9a4f-0f365cc980ee)

original image:  
![image](https://github.com/user-attachments/assets/0601c6a6-9029-489c-893e-1f12d00dc5bc)

---

ARM astcenc exhaustive:  
![image](https://github.com/user-attachments/assets/f2d3e2f4-1f1b-4d79-b2b2-64d02a17818f)

basisu comp_level=0 (fastest):  
![image](https://github.com/user-attachments/assets/43f42191-6cb7-4217-abf9-bc0f806082ef)

original image:  
![image](https://github.com/user-attachments/assets/2b026aa9-9f5d-472e-bc1f-1fb900fd83d3)

---

ARM astcenc exhaustive:  
![image](https://github.com/user-attachments/assets/f809e9a3-a322-496b-ab50-a21911207c7d)

basisu:  
![image](https://github.com/user-attachments/assets/d97bc96b-e774-4180-8c5f-dc749b5e8932)

original image:  
![image](https://github.com/user-attachments/assets/465e9199-278c-4d9c-833b-695f79f687bf)

--- 
