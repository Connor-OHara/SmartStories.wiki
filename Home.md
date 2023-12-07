# SmartStories
This GitHub page describes the project and provides instructions, code, and hardware setups so that anyone can recreate the project.

# Team Members

Connor O'Hara, Daniel Terrell, Robert Bayer

# Project Description
SmartStories is a Raspberry PI-controlled AI-powered fairy-tale-generating children’s entertainment device. The project utilizes Google’s text-to-speech API to take a spoken prompt from the user. The prompt is passed into GPT 4. From here, it is broken down and then fed to DALLE 2 to generate images. Then, as the PI reads the story to the children, it displays the generated images on a screen to make the story feel more lively.

# Parts List

| Part | Description | Link |
|---|---|---|
| Raspberry Pi | Raspberry Pi 4 Model B | [Amazon](https://www.amazon.com/Raspberry-Model-2019-Quad-Bluetooth/dp/B07TD42S27/ref=asc_df_B07TD42S27/?tag=&linkCode=df0&hvadid=380013417597&hvpos=&hvnetw=g&hvrand=1957032308805585891&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9060223&hvtargid=pla-774661502856&mcid=bb80b68c0d163fbd9e88c623f6ed8c4c&ref=&adgrpid=77922879259&gclid=Cj0KCQiA35urBhDCARIsAOU7Qwkjj2N32AGh2whXUK_Ogp_puLBe-zXFm7p9feiTtoxxHu6yd3ZZz7saAhEHEALw_wcB&th=1) |
| Display | Raspberry Pi Display V1.1 | [Amazon](https://www.amazon.com/Raspberry-Pi-7-Touchscreen-Display/dp/B0153R2A9I/ref=asc_df_B0153R2A9I/?tag=hyprod-20&linkCode=df0&hvadid=198093101467&hvpos=&hvnetw=g&hvrand=4311572734010948793&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9060223&hvtargid=pla-378617883326&psc=1&mcid=5ce70dae24e7321fb9c2fa80b99a732b&gclid=Cj0KCQiA35urBhDCARIsAOU7Qwmdh9hV4n8HLwwMMVZYcxkEfUKtCS7TC4i4cexnMaeTHyhxbOu2v_QaAoOyEALw_wcB) |
| Microphone | Mini USB Microphone | [Adafruit](https://www.adafruit.com/product/3367?gad_source=1&gclid=Cj0KCQiA35urBhDCARIsAOU7QwkiuBVZTYd5D6t3PBqZuUp6ylpcfJ83huYcisZoye682M0gpVEqZ60aAhBREALw_wcB) |
| Speaker | Audio Jack Speaker | [Walmart](https://www.walmart.com/ip/RONSHIN-Portable-Computer-Speakers-USB-Powered-Desktop-Mini-Speaker-Bass-Sound-Music-Player-System-Wired-Small-Speaker/456510005) |
| LED Array | NeoPixel | [Adafruit](https://www.digikey.com/en/products/detail/adafruit-industries-llc/3919/9658068?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_Medium%20ROAS%20Categories&utm_term=&utm_content=&utm_id=go_cmp-20223376311_adg-_ad-__dev-c_ext-_prd-9658068_sig-Cj0KCQiA35urBhDCARIsAOU7QwnqkPnTZBR7gY6ih8k1XNlwe5AUOKFZHMWirH3XGicrwXYhpPA7BgkaAsxcEALw_wcB&gad_source=1&gclid=Cj0KCQiA35urBhDCARIsAOU7QwnqkPnTZBR7gY6ih8k1XNlwe5AUOKFZHMWirH3XGicrwXYhpPA7BgkaAsxcEALw_wcB) |
| Breakout | PWM Breakout | [Adafruit](https://www.adafruit.com/product/1411) |

# Hardware Setup
Use the following markers for easy of sight:
- Purple represents visual components
- Green represents audio components
- Blue represents the controller
- Orange represents interrupt components.

![HardwareHookUpSmastStories drawio](https://github.com/Connor-OHara/SmartStories/assets/92762757/bc9ee06e-522b-4232-bfd8-1dcde5fec61e)


# APIs
| API | Link to Library | Link to key |
|---|---|---|
| OpenAI | [Library](https://platform.openai.com/docs/libraries/python-library) | [Key](https://openai.com/blog/openai-api)
| Google Text-to-Speech | [Library](https://gtts.readthedocs.io/en/latest/module.html) | Not Required

# Program Flow
![SmartStoriesProgram drawio (1)](https://github.com/Connor-OHara/SmartStories/assets/92762757/d447ff87-797b-41a9-8b2e-e1aa5e772784)

# Case Design
The case was laser-cut using a box layout from [MakerCase](https://en.makercase.com/#/). The materials used were cast acrylic and pine wood.

Put image of completed box here

# C++ Code
The primary software for the project is C++, which calls the Python code and several Linux bash commands.
Add Link Here

# Python Code
The APIs for the project are communicated through the Python script.

Python Script - [SmartStories.py](https://github.com/Connor-OHara/SmartStories/blob/main/SmartStories.py)

# Guide
Below is a step-by-step guide on how to operate the project properly.
1) Hold the button and speak clearly into the microphone. Once you finish describing your story, release the button.
2) Wait for the Raspberry Pi to complete its communication to OpenAI
3) Listen to the story and enjoy the show.

Here is a video demonstration - Add Link
