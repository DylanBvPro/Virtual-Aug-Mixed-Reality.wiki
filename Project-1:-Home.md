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
*(Insert concept sketch image here)*

From this point forward, the focus shifted to arranging the models, adjusting scale and lighting, and rebuilding the overall look of the knick‑knack within Unity’s environment.

---

## 3. Walkthrough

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

**Development Assistance**  
- GitHub Copilot provided support during development and debugging.
- **Varsha Govardhanam** — troubleshooting and brainstorming support, including Unity/Blender import–export guidance and collision setup assistance.

**Writing & Editing Support**  
- Copilot assisted with spelling, punctuation, and clarity improvements throughout this wiki page.

---

## 5. Final Thoughts / Conclusion