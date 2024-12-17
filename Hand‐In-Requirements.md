# Hand-In Requirements
[Source](https://learnit.itu.dk/pluginfile.php/398502/mod_resource/content/1/Optimization%20%20Profiling%20Lecture.pptx.pdf),
[Source](https://learnit.itu.dk/pluginfile.php/402790/mod_resource/content/1/The%20Hand-In%20Practicalities.pdf)

**2 deliverables (handed in together in the online hand-in):**
### Unity Project
- Must use ECS programming for all your logic (exemption for stuff that is not supported
like UI and camera)
- Must have a config file to adjust scale of simulation with at least 2 parameters
  - Num of unites spawned
  - Size of grid
  - Particle limit 
  - Etc.
- Must use Unity editor 2022.3.39f1 or later
- Must use Unity [entity package](https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/index.html) 1.3.2 or later
- Must use unity [physics package](https://docs.unity3d.com/Packages/com.unity.physics@1.3/manual/index.html) 1.3.2 or later
  - Use colliders and rigibodides as part of the simulation
  - (Optional) Joints
  - (Optional) Raycast
- The project should primarily be a simulation and not a game
- You WILL NOT be judged on: Game design, assets, gameplay, graphics.
- You WILL BE be judged on:
   - Meeting the hard requirements
  - Reasoning about implementation details
  - Scalability and performance of your projects

### Project Report
- Should be 10 - 15 pages
- Broadly speaking, it should cover:
  - theory taught in the course, and
  - your process in developing and optimizing your project
- Chapter explaining the design of the game and the most critical systems involved
- Chapter about what you could further optimize or improve if going further with the project. Reflecting on the project and the optimizations you did along the way
- You don’t need to explain any of the theory you have learned so far in the project - only insofar as you need to explain a specific design decision. You will be quizzed in the exam on theory
- Chapter documenting profile captures
  - You should be able to run the simulation in single threaded → multithreaded mode.
  - You should also be able to run your simulation at different loads and compare and contrast the performance at different load sizes (e.g. 1.000 entities vs 100.000 entities vs 1.000.000 entities being simulated) Compare and analyze
- Profile and analyze your game running for a while with both single threaded and multithreaded. Capture that data and show it in table
  - Tool you should use: [Profile analyzer](https://docs.unity3d.com/Packages/com.unity.performance.profile-analyzer@1.2/manual/index.html)
- Capture images from the profiler and reason about the cost of your systems