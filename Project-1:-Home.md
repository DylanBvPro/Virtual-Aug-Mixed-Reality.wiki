# Project Overview: AR Knick‑Knack

## 1. Project Goal

The goal of this project is to create a small, meaningful Augmented Reality experience that blends a real‑world location with a playful, interactive digital object.  
The AR knick‑knack acts as a miniature tribute to a place that matters to you—somewhere personal, memorable, or emotionally significant. By anchoring the experience to a physical object (such as a Merge Cube), the project explores how digital artifacts can enhance, reinterpret, or preserve the feeling of a real location.

The knick‑knack combines several creative elements:  
- A physical base that appears through webcam‑based AR tracking  
- A collection of 3D models—some sourced, some self‑created—that visually represent the chosen location  
- Ambient audio and lighting that help convey the atmosphere of the place  
- Dynamic information such as local time or weather that keeps the scene feeling alive and connected to the real world  
- Optional expansions that explore how multiple AR objects can coexist or how the scene can shift based on environmental conditions

Overall, the project is about experimenting with how AR can turn personal memories, environments, and stories into interactive digital sculptures.

---

## 2. Documentation

After developing the initial concept, I first explored a design inspired by a snow‑globe‑style trinket featuring the Eiffel Tower.  
See below:

<img width="186" height="271" alt="image" src="https://github.com/user-attachments/assets/ca6065f5-395b-4001-9206-d1cf77d6df95" />

The original idea was to combine this with a square base, creating a small container‑style knick‑knack. I planned to place a floating iron‑ore rock above the town inside the container and experiment with glass‑like light refraction to give the piece a more dynamic, polished look.

However, once I began building the trinket in Blender, I ran into significant issues importing the model into Unity. These problems became frequent enough that they’re documented more thoroughly in **Section 5**. While troubleshooting, I also found myself liking the design less and less, so I decided to restart and create a second version of the knick‑knack.

The glass‑refraction effect had to be removed entirely because Unity could not import it correctly. Below are the updated sketch concepts showing how the design evolved.

<img width="979" height="369" alt="image" src="https://github.com/user-attachments/assets/c6d7d836-3751-4f17-af3b-803ee7967c53" />

<img width="832" height="410" alt="image" src="https://github.com/user-attachments/assets/8b5cab11-4685-4abd-88c9-82c0228cf2f6" />

<img width="850" height="529" alt="image" src="https://github.com/user-attachments/assets/82c0fa18-6948-4704-9166-514f07524b8a" />

I was especially happy with how the iron‑ore rock developed in Blender. I created custom shaders that allowed it to shift between shiny and dull depending on lighting, with a randomized pattern similar to real ore. Unfortunately, these shaders also failed to transfer properly into Unity (again, see Section 5 for details). As a result, I had to replace the effect with a simplified Unity‑based texture, which was disappointing compared to the original vision.

Iron Ore Image Model Was Based On:

<img width="600" height="375" alt="image" src="https://github.com/user-attachments/assets/185aa951-2a01-4ed3-8a54-39988b55ec1e" />

Original Iron Ore Model:

<img width="404" height="325" alt="image" src="https://github.com/user-attachments/assets/6c7278b5-af81-49c2-aed4-d4eeae53f32f" />

Iron Ore Shaders:

<img width="1214" height="539" alt="image" src="https://github.com/user-attachments/assets/5ec2df08-a712-4bc3-9213-08b63e036a10" />

After I was finally able to bring all the assets into Unity, I recreated the textures in a very minimal way. This was partly due to time constraints and partly because I was still frustrated with Blender after the earlier import issues. Once the simplified textures were in place, I began assembling all the components directly inside Unity.

**Concept Sketch:** 
 
<img width="598" height="691" alt="image" src="https://github.com/user-attachments/assets/a56e868a-c370-4fdb-b77e-935cb912b5e6" />

From this point forward, the focus shifted to arranging the models, adjusting scale and lighting, and rebuilding the overall look of the knick‑knack within Unity’s environment.

Next came the scripting and the dynamic behavior of the knick‑knack. I wanted the scene to visually change depending on the time of day, giving the piece a more “alive” and reactive feel. To achieve this, I introduced two spheres—one representing the sun and one representing the moon. Only one is visible at a time, depending on the current hour. I also added nighttime fog, reduced the main light intensity during evening hours, and placed small light sources throughout the town to create a warm, nighttime atmosphere.

In addition to time‑based changes, I implemented four core weather conditions: **clear**, **cloudy**, **rain**, and **snow**. Based on the weather returned by the API, the scene updates by enabling particle systems, adding supplemental models, and playing ambient sound effects that match the conditions. These elements help the knick‑knack feel connected to the real world rather than being a static display.

Next was the iron‑ore element. I wanted the ore to float and bounce around inside the snow‑globe portion of the knick‑knack, giving the scene a sense of motion and whimsy. This turned out to be surprisingly difficult due to several early mistakes (see Section 5 for details), but after multiple iterations, the behavior became stable and worked as intended.

For more information on what features were cut, what bugs remain, and what I would like to implement in the future, see **Section 5**.

<img width="220" height="338" alt="image" src="https://github.com/user-attachments/assets/e378f1a0-509b-4b89-8930-8597aceb789e" />

<img width="362" height="329" alt="image" src="https://github.com/user-attachments/assets/65b5c2f3-f643-4f78-a906-586d1ac32f8e" />

Next came the second knick‑knack. For this one, I wanted to take a different approach. Since many of the dynamic features—like weather changes or time‑of‑day transitions—aren’t always easy to demonstrate on command, I decided to create a **control cube**. Depending on which face of the cube is oriented toward the camera, it changes the settings of the main knick‑knack in real time. This essentially acts as a visual “debug controller,” allowing me to force specific conditions for testing and demonstration.

<img width="244" height="221" alt="image" src="https://github.com/user-attachments/assets/b1692ee5-1f4e-4ce2-962c-50d341e33aa5" />

<img width="208" height="188" alt="image" src="https://github.com/user-attachments/assets/e7af1d72-5774-4972-8f97-20ce4241e013" />

While the control cube can be a bit finicky at times, it works relatively well as long as the camera tracking behaves. It made testing far easier and allowed me to reliably showcase features that would otherwise depend on unpredictable real‑world data.

If the program does not run as expected, the most likely cause is that certain files were not pushed correctly due to the `.gitignore` configuration. To run the project successfully, you will need the following:

- **Unity** (latest version)
- **Vuforia** (latest version)
- **A valid Weather API key**

Make sure all required Unity project files, Vuforia packages, and configuration assets are present before launching the scene.

---

## 3. Walkthrough

Attached below is the walkthrough video. The recording provides additional background information and includes a full demonstration of the knick‑knack in action.

[Youtube](https://youtu.be/IpcrliE2LnI)

Due to the difficult and sometimes finicky nature of capturing clean images from Unity while the AR program is running, some of the screenshots may appear slightly lower in quality. I apologize for that in advance.

To use the main knick‑knack cube, begin by facing the **“1”** side of the tracking cube toward the camera. This is the correct orientation for the initial view. From there, you can rotate the cube left or right to reveal the other sides and their corresponding information.  
Below are several images showcasing each face of the cube.

<img width="267" height="373" alt="image" src="https://github.com/user-attachments/assets/285a9e68-2132-49f6-b90b-b4e65bcfa5ef" />

<img width="239" height="372" alt="image" src="https://github.com/user-attachments/assets/0e7da3b6-7af2-4a1f-ae69-3700e6d4bb75" />

To use the **debug cube**, place it within the camera’s frame as well. Its orientation is more sensitive than the main tracking cube, so you may need to experiment a bit to find the correct alignment. When positioned properly, the text on the debug cube will appear upright and readable to the camera.

<img width="175" height="188" alt="image" src="https://github.com/user-attachments/assets/e8bf9f6d-388c-49f5-adf1-7c4a9352f45d" />

<img width="348" height="364" alt="image" src="https://github.com/user-attachments/assets/f1c8da88-4879-4e60-a043-9881801c9505" />

<img width="398" height="344" alt="image" src="https://github.com/user-attachments/assets/4fbc8ddd-9d71-41c1-98b9-ca94087dc277" />

---

## 4. Acknowledgements

**Tools & Engines**  
- **Blender**, **Unity**, and **Vuforia** — core tools used throughout the AR development pipeline.

**Tutorial & Learning Resources**  
- **Gleb Alexandrov** (YouTube) — Blender/Unity workflow help  
- **FAR Gaming** (YouTube) — Blender/Unity workflow help  
- **blenderian** (YouTube) — Blender/Unity workflow help  
- **WiseFrog** (YouTube) — Blender/Unity workflow help  
- **FireDragonGameStudio** (YouTube) — Blender/Unity workflow help  
- And many more creators whose tutorials supported the modeling and AR setup process

**3D Assets**  
- **Stylized Clouds** by *PolyOne Studio*  
- **Low Poly Houses – Free Pack** by *Palmov Island*

**2D Assets**  
- Various online sources for photographic textures used in the project.

**Development Assistance**  
- GitHub Copilot provided support during development and debugging.
- **Varsha Govardhanam** — troubleshooting and brainstorming support, including Unity/Blender import–export guidance and collision setup assistance.

**Writing & Editing Support**  
- Copilot assisted with spelling, punctuation, and clarity improvements throughout this wiki page.

---

## 5. Final Thoughts / Conclusion

### Known Bugs
- Occasionally, the iron‑ore rock will spawn outside the glass trinket shell.  
- The camera may fail to track properly if the cube is not oriented correctly (e.g., if the numbers appear reversed to the camera).  
- Lighting inconsistencies sometimes cause the cube to appear much darker than intended.  
- Particle effects may leak outside their intended boundaries.  
- The camera can accidentally detect the wrong side of the debug cube while it’s being rotated, triggering an incorrect mode.  
- Sound levels are not fully normalized.
- Models occasionally clip through each other—not because they move incorrectly, but because Unity sometimes renders them in the wrong depth order.
- A recurring and extremely disruptive issue: **“Unity Vuforia Engine: Failed Driver Config Load Error.”**  
  This error appeared at random, often halting progress for 30 minutes to an hour before resolving itself without explanation. It caused significant delays and was completely unpredictable.

---

### Things to Implement in the Future
- Add proper light refraction to create realistic glare and reflections on the glass.  
- Have the sun and moon move according to their real‑world positions rather than remaining stationary.  
- Allow the iron‑ore rock to move independently of the cube, creating a “shakeable snow‑globe” effect. This feature was cut but remains a goal for future development.  
- Remove unused or outdated code.  
- Improve naming conventions and clean up project bloat.

---

### Takeaways
This project was incredibly interesting and rewarding, but also challenging. Blender’s finicky behavior—especially when transferring advanced textures into Unity—was a major source of frustration. Unity, on the other hand, became much easier to work with once I shifted toward using its built‑in tools and assets rather than trying to script everything from scratch.

Despite the hurdles, the project provided valuable experience in AR development, asset pipelines, and dynamic scene design.

