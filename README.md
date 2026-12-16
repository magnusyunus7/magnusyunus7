<h1 align="center">Hi, I'm Magnus</h1>
<p align="center">
  <b>Computer Science &amp; Design @ SUTD</b> · Aspiring AI Engineer · Singapore<br/>
</p>

<p align="center">
  <a href="https://linkedin.com/in/magnusyunus7"><img src="https://img.shields.io/badge/LinkedIn-magnusyunus7-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:magnusyunus7@gmail.com"><img src="https://img.shields.io/badge/Email-magnusyunus7%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Graduating-May%202027-2ea44f?style=flat" alt="Graduating May 2027"/>
</p>

---

### About me

- Final-year **Computer Science & Design** student at the Singapore University of Technology and Design, graduating **May 2027**
- Interested in **applied AI**: LLM fine-tuning, RAG, agents, and getting AI to work reliably inside real organisations
- Also into **low-level systems**: static recompilation, emulation, graphics and performance work. My current side project brings a PS2 game to PC natively
- I enjoy taking a messy, real-world problem apart, understanding how the existing system works, and building something that holds up in practice
- Currently looking for **AI Engineer** related roles starting mid-2027

### Experience

**IT & Digital Intern, Bluebell Singapore Pte Ltd** · Jun 2026 – Aug 2026
- Built an end-to-end **SharePoint** service ticket system and an interactive **Microsoft 365** training portal for company-wide adoption
- Supported post-cyberattack recovery and device remediation, and wrote automation scripts that streamlined the team's file-scanning operations

**AI Intern, Kuok (Singapore) Limited** · Sep 2025 – Jan 2026
- Built an end-to-end Python pipeline for an internal knowledge chatbot: PDF extraction with **Azure OpenAI** → structured JSONL datasets → fine-tuning a **Qwen**-based LLM with **Axolotl**
- Tested whether fine-tuning alone could reach RAG-level quality through systematic experiments (hyperparameters, dataset expansion, architecture changes), reaching ~73% response accuracy and identifying limits in numerical precision

### Featured project

#### [Shadow Hearts: Covenant — native PC port](https://github.com/magnusyunus7/Shadow-Hearts-Covenant-PC-port) *(In progress)*

A native Windows port of the PS2 RPG *Shadow Hearts: Covenant*, made by **statically recompiling** the game's MIPS (R5900) code to C++ with [PS2Recomp](https://github.com/ran-j/PS2Recomp). It is not an emulator: the game code runs as compiled C++, while a custom runtime covers the PS2 hardware it expects.

- **Where it stands:** boot to title, story movies, field exploration, battles and memory-card saves all work. All 361 disc 1 areas load in automated sweeps, and disc 2 boots after a disc change
- **Graphics:** Vulkan GS output, VU1 microcode translated to C++ and run on helper threads, and an AVX2 software rasteriser with pixel-exact fast paths
- **Sound and I/O:** the IOP sound driver is translated to C++ ahead of time, SPU2 audio is timed to real time, and FFmpeg decodes the MPEG movies. Controller support includes DualShock 4 / DualSense vibration
- **Debugging and testing:** 68+ logged fixes, each traced to its root cause (host watchpoints, GS/VIF captures, live probes). Soak tests run 20 saves with random input, plus AddressSanitizer runs
- **Speed:** field areas at about 48–60 fps, title screen and menus at full speed

No game code or data is in the repository; you dump your own disc.

### Other projects

| Project | What it is | Stack |
|---|---|---|
| [**AstroDX-autocharter**](https://github.com/magnusyunus7/AstroDX-autocharter) | Local app that turns an uploaded song into an AstroDX draft chart: timing check, section analysis, level-paced generation and `.adx` export *(Development paused)* | Python |
| [**foobar2000-discordrpc-reborn**](https://github.com/magnusyunus7/foobar2000-discordrpc-reborn) | Spotify-style Discord Rich Presence for foobar2000, with album art and a live progress bar | Python |
| [**seitokai-offline-server**](https://github.com/magnusyunus7/seitokai-offline-server) | Offline server that keeps discontinued Interactive Studio mobile games playable: replays recorded traffic, serves local CDN files with a fallback, and supports custom configs | Python |
| [**NLP-Final-Project-Team-24**](https://github.com/magnusyunus7/NLP-Final-Project-Team-24) | GPT-2 and AdamW implemented from scratch, XNLI fine-tuning, HANS evaluation and de-biasing (SUTD 50.040) | Python, PyTorch |
| [**EmpathyVisualNovel**](https://github.com/magnusyunus7/EmpathyVisualNovel) | Visual novel built for an SUTD humanities project | Ren'Py |

### Tech I work with

**Languages**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white" alt="C++"/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black" alt="C"/>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin"/>
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white" alt="C#"/>
<img src="https://img.shields.io/badge/MIPS%20Assembly-555555?style=flat" alt="MIPS Assembly"/>
<img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white" alt="PowerShell"/>

**AI / ML**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch"/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face"/>
<img src="https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat&logo=microsoftazure&logoColor=white" alt="Azure OpenAI"/>
<img src="https://img.shields.io/badge/LLM%20Fine--Tuning%20(Axolotl)-6E40C9?style=flat" alt="LLM Fine-Tuning"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white" alt="Jupyter"/>

**Systems & graphics**<br/>
<img src="https://img.shields.io/badge/Vulkan-AC162C?style=flat&logo=vulkan&logoColor=white" alt="Vulkan"/>
<img src="https://img.shields.io/badge/SIMD%20(AVX2)-0071C5?style=flat&logo=intel&logoColor=white" alt="SIMD (AVX2)"/>
<img src="https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white" alt="FFmpeg"/>
<img src="https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white" alt="CMake"/>
<img src="https://img.shields.io/badge/MSVC-5C2D91?style=flat&logo=visualstudio&logoColor=white" alt="MSVC"/>
<img src="https://img.shields.io/badge/Static%20Recompilation-333333?style=flat" alt="Static Recompilation"/>

**Platforms & tools**<br/>
<img src="https://img.shields.io/badge/Microsoft%20365-D83B01?style=flat&logo=microsoftoffice&logoColor=white" alt="Microsoft 365"/>
<img src="https://img.shields.io/badge/SharePoint-0078D4?style=flat&logo=microsoftsharepoint&logoColor=white" alt="SharePoint"/>
<img src="https://img.shields.io/badge/Android%20Studio-3DDC84?style=flat&logo=androidstudio&logoColor=white" alt="Android Studio"/>
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black" alt="Firebase"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white" alt="Figma"/>

---

<p align="center"><i>Open to AI Engineer opportunities in Singapore — feel free to reach out.</i></p>
