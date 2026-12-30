<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Real-Time Face Tracking in C++ for Linux

This C++ demo project implements real-time face tracking on Linux. It runs model inference on webcam input and real-time video streams, and can be built on Ubuntu 22.04.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

## Demo Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=FVo7PPVBgfQ) to see it in action.

[![Face tracking on Linux demo video](https://img.youtube.com/vi/FVo7PPVBgfQ/0.jpg)](https://www.youtube.com/watch?v=FVo7PPVBgfQ)

## Install Dependencies

- Build OpenCV for your platform by following this [OpenCV build guide](https://gist.github.com/kleysonr/c0752306bb6c021a1ff3c448996636ee).
- Install the Vulkan SDK by running `./install.sh`.

## How to Build

From the project folder, run:
```bash
./build.sh
```

## How to Run

From the build folder, run:
  ```bash
  ./<executive file name> --frame_num <frame number>
  ```
For example:
  ```bash
    ./face_track --frame_num 150
  ```	
To save the tracking output as a video file, run:
  ```bash
    ./<executive file name> --video_out true
  ```
For example:
  ```bash
    ./face_track --video_out true
  ```	
`TrackData` contains one cropped face image per person, which can be used later for face recognition:
  ```bash
    TrackData track_data = GetTrackData(frame, tracks);
  ```

## Improvement

To add identity recognition to this project, use the [KBY-AI Face Recognition SDK](https://github.com/kby-ai/Face-Recognition-SDK).

## 📞 Contact Us

To request the SDK, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>
