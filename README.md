### Keith Rwezahura (Kama)

I'm a Computer Engineering student at NJIT, in the Albert Dorman Honors College, and I graduate in December 2028. I grew up in Kampala, Uganda.

I'm most interested in robotics and embedded systems, especially when they help people do something they otherwise couldn't. Gaze Arm is a good example: someone who can't use their hands can pick up a cup just by looking at it.

**What I'm working on now:** gaze estimation research at NJIT. We're trying to tell where someone is looking using only a webcam, with a Tobii eye tracker for ground truth. On 10 participants the model had never seen, I got the error down from 3.62° to 2.48°. Most of that came from finding that the camera and the eye tracker were about 0.45 seconds out of sync, then rebuilding the labels. This semester I'm also taking Microprocessors, Electronics and Circuits II.

| Project | What it does | Built with |
|---|---|---|
| [**Gaze Arm**](https://github.com/rwezzy/gaze-arm) | Look at an object and a robot arm picks it up. Won the Viam "Fine Motor Skills" hackathon in Sept 2026. | MediaPipe, RealSense D435, xArm6, Viam |
| [**SoundScope**](https://github.com/rwezzy/soundscope) | Finds where a sound came from with a 4-mic array (SRP-PHAT), then marks that spot in a depth camera view. | Python, reSpeaker XVF3800, Orbbec Gemini 2 |
| [**ZoneLogic**](https://github.com/rwezzy/ZoneLogic-Tripwire) | You draw zones on a video and set rules like "person AND car in the crosswalk." When a rule is broken, it logs the time with a clip and a screenshot. I built it alone in one day. | FastAPI, SQLite, pytest |
| [**OmniRing**](https://github.com/rwezzy/omniring) | A ring that recognizes hand gestures from its motion sensor, with the classifier running on the chip itself. Still in progress. | nRF52840, Edge Impulse, C++ |

You can find more on my site, **[rwezzy.github.io](https://rwezzy.github.io)**, or on [LinkedIn](https://www.linkedin.com/in/keith-rwezahura). I'm looking for Summer 2027 internships in robotics, embedded systems and hardware.
