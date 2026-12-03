# Picrawler

Picrawler Python library and examples for Raspberry Pi.

Quick Links:

- [Picrawler](#picrawler)
  - [Docs](#docs)
  - [Installation](#installation)
    - [install tool](#install-tool)
    - [robot-hat library](#robot-hat-library)
    - [vilib library](#vilib-library)
    - [picrawler library](#picrawler-library)
  - [About SunFounder](#about-sunfounder)
  - [Contact us](#contact-us)

----------------------------------------------

## Docs

- <https://docs.sunfounder.com/projects/pi-crawler/en/latest/>

----------------------------------------------

## Installation

- <https://docs.sunfounder.com/projects/pi-crawler/en/latest/python/python_start/install_all_modules.html>

### install tool

```bash
sudo apt install git python3-pip python3-setuptools python3-smbus
```

### robot-hat library

```bash
cd ~/
git clone -b 2.5.x --depth=1 https://github.com/sunfounder/robot-hat.git
cd robot-hat
sudo python3 install.py
```

### vilib library

```bash
cd ~/
git clone --depth=1 https://github.com/sunfounder/vilib.git
cd vilib
sudo python3 install.py
```

### picrawler library

```bash
cd ~/
git clone --depth=1 https://github.com/sunfounder/picrawler.git
sudo pip3 install ~/picrawler --break-system-packages
```

----------------------------------------------

## Examples

Run examples with `sudo` (required for GPIO/servo access):

```bash
sudo python3 ~/picrawler/examples/1_move.py
```

| # | Example | Description |
|---|---------|-------------|
| 0 | `0_calibration.py` | Servo calibration helper |
| 1 | `1_move.py` | Basic movement control |
| 2 | `2_keyboard_control.py` | W/A/S/D keyboard control |
| 3 | `3_sound_effect.py` | Play sound effects |
| 4 | `4_avoid.py` | Obstacle avoidance with ultrasonic |
| 5 | `5_display.py` | Camera / computer vision display |
| 6 | `6_record_video.py` | Record video from camera |
| 7 | `7_bull_fight.py` | Bull fight interactive game |
| 8 | `8_treasure_hunt.py` | Treasure hunt game |
| 9 | `9_preset_actions.py` | Pose demonstration (wave, nod, etc.) |
| 10 | `10_do_single_leg.py` | Adjust single leg posture |
| 11 | `11_record_new_step.py` | Record custom steps via keyboard |
| 12 | `12_twist.py` | Twist / body rotation |
| 13 | `13_emotional_robot.py` | Emotional expression robot |
| 14 | `14_do_step.py` | Custom step coordinate control |
| | `servo_zeroing.py` | Servo zeroing utility (not numbered) |
| 15 | `15_stt.py` | Speech-to-text demo |
| 16 | `16_tts.py` | Text-to-speech demo |
| 17 | `17_voice_active_crawler_gpt.py` | Voice AI with GPT-4o |
| 18 | `18_voice_active_crawler_ollama.py` | Voice AI with Ollama (local) |
| 19 | `19_voice_active_crawler_doubao.py` | Voice AI with Doubao (Chinese) |

----------------------------------------------

## Custom Fork Notes

### Repository Overview
This fork integrates with Sunfounder's refactored Picrawler library (v2.1.3+), which now features a more modular architecture with built-in AI/LLM capabilities:

**Updated picrawler/ module** (new in origin):
- `picrawler/picrawler.py` - Core 4-legged spider robot control with gait library
- `picrawler/voice_assistant.py` - Voice assistant base class (wraps robot_hat.voice_assistant)
- `picrawler/llm.py` - LLM interface (wraps robot_hat.llm)
- `picrawler/stt.py` - Speech-to-text interface (wraps robot_hat.stt)
- `picrawler/tts.py` - Text-to-speech interface (wraps robot_hat.tts)

**New examples showcasing the AI integration**:
- `examples/voice_active_crawler.py` - Base VoiceActiveCrawler class
- `examples/18_voice_active_crawler_gpt.py` - GPT-4o integration with wake word, camera, keyboard
- `examples/19_voice_active_crawler_doubao.py` - Doubao (Chinese AI) integration
- `examples/20_voice_active_crawler_ollama.py` - Local Ollama LLM integration
- `examples/17_online_llm_test.py` - LLM test utility

### Custom Fork Features
The `gpt_examples/` directory contains a **custom AI spider implementation** using the older OpenAI Assistant API pattern (before the refactored voice_assistant module). This shows an alternative approach to AI integration.

**Custom Implementation Details**:
- Uses OpenAI Assistant API with custom instructions for spider robot persona
- Full STT/TTS with image analysis capability
- Action executor with LED status indicators
- Preset actions via `preset_actions.py` with `actions_dict`

### Actions Available in actions_dict (gpt_examples/preset_actions.py)
✅ `sit`, `stand`, `look_up`, `look_down`  
✅ `look_left`, `look_right`, `wave_hand`, `shake_hand`  
✅ `fighting`, `excited`, `play_dead`, `nod`, `shake_head`  
✅ `warm_up`, `push_up`  
⚠️ `dance` - defined but commented out in actions_dict  
⚠️ `turn_left`, `turn_right` - not defined in this version  

### Current Status
✅ Core picrawler library fully functional with gait library  
✅ New voice_assistant module provides integrated AI solution  
✅ Old gpt_examples/ custom implementation is working alternative  
✅ STT/TTS modules available in picrawler/  
⚠️ sounds_dict in preset_actions.py is empty - no sound effects implemented yet  
⚠️ Your old gpt_examples/ may be redundant now - consider using the new voice_active_crawler examples instead

### Recommended Next Steps
The origin repo now has a **better integrated AI solution** via the `VoiceActiveCrawler` class. Consider:
1. **Migrating gpt_examples/** to use the new `examples/18_voice_active_crawler_gpt.py` approach
2. Testing the new `picrawler/voice_assistant.py` for easier integration
3. Exploring `examples/20_voice_active_crawler_ollama.py` for offline AI options
4. Using `examples/3_sound_effect.py` and the `musics/` directory for sound effects

### Setup
```bash
# Install base dependencies
sudo apt install git python3-pip python3-setuptools python3-smbus
cd ~/
git clone -b 2.5.x --depth=1 https://github.com/sunfounder/robot-hat.git
cd robot-hat
sudo python3 install.py

git clone --depth=1 https://github.com/sunfounder/vilib.git
cd vilib
sudo python3 install.py

# Install picrawler
git clone --depth=1 https://github.com/sunfounder/picrawler.git
cd picrawler
sudo pip3 install ~/picrawler --break-system-packages

# Optional: Install dependencies for AI examples
sudo pip3 install -U openai openai-whisper SpeechRecognition --break-system-packages
sudo apt install python3-pyaudio sox
```

### Running Examples

**New Voice AI Examples (Recommended)**:
```bash
# GPT-4o with voice wake word and camera
sudo python3 examples/18_voice_active_crawler_gpt.py

# Ollama (local LLM)
sudo python3 examples/20_voice_active_crawler_ollama.py

# Doubao (Chinese AI)
sudo python3 examples/19_voice_active_crawler_doubao.py

# LLM test
sudo python3 examples/17_online_llm_test.py
```

**Old Custom AI Spider**:
```bash
# Voice input (with camera) - requires keys.py setup
sudo python3 gpt_examples/gpt_spider.py

# Keyboard input
sudo python3 gpt_examples/gpt_spider.py --keyboard

# Without image analysis
sudo python3 gpt_examples/gpt_spider.py --keyboard --no-img
```

**Preset Actions Demo**:
```bash
sudo python3 examples/14_preset_actions.py
```
